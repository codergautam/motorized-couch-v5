# AGENTS.md

Notes for anyone (human or AI agent) working in this repo.

## What this is

A motorized couch. Two e-bike batteries in parallel (about 2 kW combined), VESC
motor controllers, a Raspberry Pi 4 running the control software, a Logitech
F310 gamepad for driving (the flight-sim joystick from v3 is retired), and a screen showing speed, power, battery, speed mode and
gear. A separately powered, homemade e-stop circuit cuts power to the motors and
shorts their phases together so the couch brakes if the driver hits the e-stop
or the power runs out. The couch is unstable coasting unpowered at speed, and
the control loop on the Pi isn't deterministic, so that e-stop matters.

The software is in `v5/`. Older versions (v1 to v4) were removed from the tree
but are in the git history, see `README.md`.

## v5 layout

- `v5/backend/`: Python, run with `uv run main.py` (on the Pi) or
  `uv run simulator.py` (anywhere, no motors).
  - `couch.py`: the control loop. 20 Hz `time.sleep` loop in a thread that
    reads the joystick, runs the racing-style throttle, does differential-drive
    inverse kinematics (`arcade_drive_ik`) and sends wheel RPM to the VESCs.
  - `drive_modes.py`: speed modes (park, neutral, chill about 3 mph, standard,
    sport about 17.6 mph), gears, `RacingThrottle`.
  - `motor_controller.py`, `detect_motor_controllers.py`: VESCs through
    pyvesc. The left VESC is on USB (`/dev/ttyACM*`, controller ID 42). The
    right one (ID 78) is reached through it over CAN, so one USB cable carries
    both motors.
  - `joystick.py`, `joystick_config.py`, `joystick_probe.py`: reads the
    controller through evdev, set up for the Logitech F310 with its switch on
    X. We're sticking with the gamepad. The adapter takes any evdev device, so
    a replacement controller only needs a new `joystick_config.py`.
  - `screen_ui.py`: the tkinter dashboard the Pi shows.
  - `simulator.py`: the real control loop with simulated motors and a top-down
    view. Use it to try control changes before they go on the couch.
  - `horn.wav`: the horn sound v3 played with pygame. v5's horn button is
    still a TODO in `couch.py`.
- The dashboard on the couch is `screen_ui.py`. v4's Electron frontend was
  never wired up or used, so v5 doesn't carry a copy of it.

## Working rules

- This drives a heavy couch with people on it. When changing control code,
  think about what happens if the input, the Pi or a cable fails mid-drive, and
  try it in `simulator.py` first.
- Comments and the backend README are written in plain, casual language that
  explains why. Match that.
- Commit messages are short and lowercase, prefixed with the version:
  `v5: steer with the left stick`.
- There are no tests. `simulator.py` is the check.

## Goal: make the couch autonomous

We want the couch to follow a route by itself and avoid obstacles, **outdoors**
(paths, sidewalks, open spaces). At first a safety driver rides on the couch
with the gamepad and the e-stop during every autonomous run. Running with no
driver aboard is the long-term goal. Current thinking, as of December 2026:

### Approach

Waypoints plus collision avoidance, the standard modular approach (ROS 2 Nav2
style), in layers:

1. **Global:** a route as a list of waypoints, and localization to know where
   the couch is on it.
2. **Local planner:** builds a short-range obstacle map from the sensors and
   picks a safe speed and turn rate every cycle.
3. **Reflex safety layer:** a microcontroller, not the Jetson and not Python,
   that reads close-range sensors, the e-stop and a heartbeat from the
   planner, and brakes the couch on its own if anything goes wrong.

Other options we looked at: reactive-only steering (simple, gets stuck in dead
ends), teach and repeat (drive the route once, replay it), mapping first with
SLAM (best indoors, so not our main tool outdoors), and end-to-end learned driving (needs lots of data and
can't be checked for safety). Teach and repeat is the beginner step and grows
into waypoints plus avoidance.

### Hardware plan

Budget is a couple thousand dollars.

- **Compute:** Jetson Orin Nano Super dev kit (about $399). The camera works
  out depth itself, so the whole GPU is free for detection and planning. It
  can wait: the first step (stop when something is close) runs on the Pi, so
  buy the Jetson once we start detecting people and cones. The Pi keeps
  running `couch.py` and the VESCs, and the Jetson sends it speed and turn
  commands. The Jetson needs its own regulated (ideally isolated) DC-DC
  supply and fuse off the packs, or motor current spikes will reset it.
- **Beginner stage:** one forward-facing stereo RGBD camera, the Orbbec
  Gemini 335L (about $360 to $415), tilted down to catch curbs and drop-offs.
  It has to be stereo because we're outdoors and pure infrared depth sensors
  wash out in sunlight. We picked it because it works out depth on the camera
  itself, so it runs on the Pi or the Jetson without using the GPU (every ZED
  needs an NVIDIA GPU for depth). Over the plain Gemini 335 it's IP65 sealed
  and has a 95 mm baseline instead of 50 mm, so depth holds up further out.
  Bare concrete in direct sun can still come back with holes in the depth,
  so treat holes as unknown and slow down. Camera plus Jetson stays under
  $1k. Plus RTK GPS (below), an IMU and wheel odometry from the VESC
  tachometers.
- **Later, before running with no driver:** 360° coverage. A 2D lidar
  (RPLidar class, a few hundred dollars, plenty at couch speeds) plus bumpers or
  ultrasonics on the edges. One forward camera can't see the corners sweep when
  the couch turns in place or anything behind it.
- **Localization (needed from the start, since we're outdoors):** plain GPS
  is off by 2 to 5 m, wider than a sidewalk, so it can't even replay a route
  well. RTK GPS (u-blox ZED-F9P class, a few hundred dollars plus a free or
  cheap correction feed) gets about 2 cm in open sky. It gets worse near tall
  buildings and under trees, so fuse it with the IMU and wheel odometry. A map
  service such as Google Maps or OpenStreetMap can give the rough route, but
  not sidewalk-level accuracy. Check Google Maps Platform's terms before using
  its routes to drive.
- **Outdoor wear:** keep the Jetson, camera and wiring dry and out of the
  heat, and expect wheel slip on grass, gravel and wet ground (it throws off
  odometry).

### Phases

1. **Groundwork in the code** (needed before anything else):
   - A command interface in real units (m/s and rad/s) to wheel RPM, using
     measured wheel size, gearing and track width. `TRACK_WIDTH` in
     `simulator.py` is a guess.
   - A switch choosing between manual and autonomous commands, where the
     gamepad and the e-stop always win. The safety driver takes over just by
     touching the gas, brake or stick, no mode change needed, and the couch
     stays in manual until they pick autonomous again.
   - Set the VESC timeout in VESC Tool so the motors brake on their own if
     commands stop arriving.
   - Odometry from VESC tachometer counts plus an IMU.
2. **Beginner autonomy, safety driver aboard:** teach and repeat with RTK GPS
   at chill speed, forward only, stop when something is within about 2 m
   ahead. The safety driver rides with the gamepad in hand and the e-stop in
   reach.
3. **Reflex layer and wireless e-stop:** commercial wireless e-stop that also
   stops on lost link, Jetson heartbeat, measured stopping distances, and a
   speed cap so the couch can always stop within what the sensors see.
4. **Real waypoints and avoidance:** waypoints from a map instead of a
   recorded drive, Nav2-style local planner, lidar and edge sensors.
5. **No safety driver:** only after many uneventful supervised hours.

### Known obstacles in the current code

- `couch.py` timing is `time.sleep` in a Python thread. Fine for driving, not
  for safety, so safety must not depend on it.
- Commands are joystick-shaped (-1 to 1 into `arcade_drive_ik`), not real units.
- `above_min_erpm` floors each wheel at 900 eRPM (about 0.8 mph) to match the
  VESC speed controller's minimum, so slow, precise moves are coarse.
- Only wheel RPM is read, there's no IMU, and the geometry isn't measured.
- Both motors depend on one USB link through the left VESC.

### Open questions

- The project description mentions three motors, but v5 drives two VESCs. Is
  there a third motor on the current couch?

Settled: we drive with the gamepad, not the joystick; autonomy is outdoors; a
safety driver rides along during autonomous runs at first.

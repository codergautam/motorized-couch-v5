# AGENTS.md

Notes for anyone (human or AI agent) working in this repo.

## What this is

A motorized couch. Two e-bike batteries in parallel (about 2 kW combined), VESC
motor controllers, a Raspberry Pi 4 running the control software, a joystick or
gamepad for driving, and a screen showing speed, power, battery, speed mode and
gear. A separately powered, homemade e-stop circuit cuts power to the motors and
shorts their phases together so the couch brakes if the driver hits the e-stop
or the power runs out. The couch is unstable coasting unpowered at speed, and
the control loop on the Pi isn't deterministic, so that e-stop matters.

Every software version lives in this repo (see `README.md`). **`v5/` is the
current one. Leave `v1-initial/` to `v4/` alone unless asked.**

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
  - `joystick.py`, `joystick_config.py`, `joystick_probe.py`: any evdev
    joystick, set up for a Logitech F310 with its switch on X.
  - `screen_ui.py`: the tkinter dashboard the Pi shows.
  - `simulator.py`: the real control loop with simulated motors and a top-down
    view. Use it to try control changes before they go on the couch.
- `v5/frontend/`: an Electron + React dashboard copied over from v4. **It
  isn't used anywhere** and was never wired up (no backend, v4 included, serves
  the `ws://localhost:8000/ws/dashboard` websocket it expects). The dashboard
  on the couch is `screen_ui.py`. Don't build on the frontend or make backend
  changes for it.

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

We want the couch to follow a route by itself and avoid obstacles, eventually
with no safety driver aboard. Current thinking, as of December 2026:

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
SLAM (mainly indoors), and end-to-end learned driving (needs lots of data and
can't be checked for safety). Teach and repeat is the beginner step and grows
into waypoints plus avoidance.

### Hardware plan

Budget is a couple thousand dollars.

- **Compute:** Jetson Orin Nano. It needs its own regulated (ideally
  isolated) DC-DC supply and fuse off the packs, or motor current spikes will
  reset it.
- **Beginner stage:** one forward-facing stereo RGBD camera (OAK-D, ZED 2i or
  RealSense D435/D455, since pure infrared depth sensors wash out in sunlight),
  tilted down to catch curbs and drop-offs. Plus an IMU and wheel odometry from
  the VESC tachometers.
- **Later, before running with no driver:** 360° coverage. A 2D lidar
  (RPLidar class, a few hundred dollars, plenty at couch speeds) plus bumpers or
  ultrasonics on the edges. One forward camera can't see the corners sweep when
  the couch turns in place or anything behind it.
- **Outdoor localization:** plain GPS is off by 2 to 5 m, wider than a
  sidewalk. RTK GPS (u-blox ZED-F9P class) gets about 2 cm. A map service
  such as Google Maps or OpenStreetMap can give the rough route, but not
  sidewalk-level accuracy. Check Google Maps Platform's terms before using its
  routes to drive.

### Phases

1. **Groundwork in the code** (needed before anything else):
   - A command interface in real units (m/s and rad/s) to wheel RPM, using
     measured wheel size, gearing and track width. `TRACK_WIDTH` in
     `simulator.py` is a guess.
   - A switch choosing between manual and autonomous commands, where the
     joystick and the e-stop always win.
   - Set the VESC timeout in VESC Tool so the motors brake on their own if
     commands stop arriving.
   - Odometry from VESC tachometer counts plus an IMU.
2. **Beginner autonomy, supervised:** teach and repeat at chill speed, forward
   only, stop when something is within about 2 m ahead. Someone aboard or
   walking alongside holds the e-stop.
3. **Reflex layer and wireless e-stop:** commercial wireless e-stop that also
   stops on lost link, Jetson heartbeat, measured stopping distances, and a
   speed cap so the couch can always stop within what the sensors see.
4. **Real waypoints and avoidance:** RTK GPS, Nav2-style local planner,
   lidar and edge sensors.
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

- The project description mentions three motors and a flight-sim joystick, but
  v5 drives two VESCs from a gamepad. Which is the current hardware?
- Indoors, outdoors or both? This decides localization and the camera.
- Riders aboard during autonomous runs, or empty?

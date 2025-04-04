It is an immersive audio system that positions the audio based on where the user's head is looking, using real-time camera data.
 
## Track.py
Open the camera
```python
cap = cv2.VideoCapture(0)
    if not cap.isOpened():
        print("Error: Could not open the camera.")
        return
```
Initialize and load dlib models
```python
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat")

if predictor is None:
        print("Error: Could not load the landmark predictor.")
        cap.release()
        return
```
Initialize variables 
```python
prev_yaw = None
prev_pitch = None
movimiento_yaw = "Center"
movimiento_pitch = "Center"
```
Detect faces using the grayscale camera image
```python
faces = detector(gray, 1)
```
Find facial landmarks
```python
landmarks = predictor(gray, face)
```
Extract specific points: eyes and nose tip
```pyhton
left_eye_left_corner = (landmarks.part(36).x, landmarks.part(36).y)
left_eye_right_corner = (landmarks.part(39).x, landmarks.part(39).y)
right_eye_left_corner = (landmarks.part(42).x, landmarks.part(42).y)
right_eye_right_corner = (landmarks.part(45).x, landmarks.part(45).y)
nose_tip = (landmarks.part(30).x, landmarks.part(30).y)
```
Calculate the center of the eyes using the average coordinates of the corners
```python
eyes_center_x = (left_eye_left_corner[0] + left_eye_right_corner[0] + right_eye_left_corner[0] + right_eye_right_corner[0]) // 4
eyes_center_y = (left_eye_left_corner[1] + left_eye_right_corner[1] + right_eye_left_corner[1] + right_eye_right_corner[1]) // 4
eyes_center = (eyes_center_x, eyes_center_y)
```
Calculate head tilt angles
 ```python
 yaw = math.atan2(nose_tip[0] - eyes_center[0], nose_tip[1] - eyes_center[1])
 yaw = math.degrees(yaw)


pitch = math.atan2(nose_tip[1] - eyes_center[1], 1)
pitch = math.degrees(pitch)
```
Detect head movement by comparing current yaw and pitch with previous values
- If yaw changes, it means the head turned left or right:
    - Pitch > 5: Right
    - Pitch <-5: Left
- If pitch changes, it means the head moved up or down:
    - Yaw > 5: Down
    - Yaw <-5: Up
```python
if prev_yaw is not None and prev_pitch is not None:
                diff_yaw = yaw - prev_yaw
                diff_pitch = pitch - prev_pitch

                if diff_yaw > 5:
                    movimiento_yaw = "Right"
                elif diff_yaw < -5:
                    movimiento_yaw = "Left"
                else:
                    movimiento_yaw = "Center"

                if diff_pitch > 5:
                    movimiento_pitch = "Down"
                elif diff_pitch < -5:
                    movimiento_pitch = "Up"
                else:
                    movimiento_pitch = "Center"
```
Update previous yaw and pitch variables
```python
prev_yaw = yaw
            prev_pitch = pitch
```
Timer to prevent CPU overload
```python
        time.sleep(0.1)
```
Pressing the "q" key closes the script, releases the camera, and removes OpenCV windows
```python
if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    cap.release()
    cv2.destroyAllWindows()
```

## Audio.py 
Initialize variables
```python
current_yaw = 0.0
current_pitch = 0.0
sinkid = 0 
```
Execute the `wpctl status` command in the OS to show available sinks
```python
command = "wpctl status | grep -A 5 'Sinks:'"
result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, universal_newlines=True)
```
Display output
```python
if result.returncode == 0:
    print("Command output:\n", result.stdout)
else:
    print(f"Error executing the command: {result.stderr}")
```
Ask the user for the sink ID and store it in the `sinkid` variable
```python
sinkid = input("Introduce sink id ")
```
Function `update_audio_values`: Updates global variables with head orientation values
```python
def update_audio_values(yaw, pitch):
    """Updates yaw and pitch values in the system."""
    global current_yaw, current_pitch
    current_yaw = yaw
    current_pitch = pitch
```
Function `update_audio_values`: Updates global variables with head orientation values 
```python
def get_current_audio_sink_id():
    """Returns the default audio sink ID."""
    return sinkid
```
Function `set_audio_sink_volume`: Adjusts left and right channel volume using PipeWire
- Use pwcli to modify the volume of the channels in the output device (sink).
- With try-except we prevent the program from stopping if an error occurs. 
```python
def set_audio_sink_volume(sink_id, left_volume, right_volume):
    try:
        command = f'pw-cli set-param {sink_id} Props {{"channelVolumes": [{left_volume:.6f}, {right_volume:.6f}]}}'
        subprocess.run(command, shell=True, check=True)
    except subprocess.CalledProcessError:
        pass  # Ignore errors to prevent crashes
```
Function smooth_transition: Smooths volume transition 
- Using linear interpolationfactor de suavizado 
```python
def smooth_transition(current_value, target_value, smoothing_factor=0.2):
    """Fast interpolation for more instantaneous changes."""
    return current_value + (target_value - current_value) * smoothing_factor
```
Function `change_audio_channels_based_on_head_movement`, Dynamically adjusts audio balance based on head movement
1. Get the sink ID from the **get_current_audio_sink** function.
2. Creates a loop to update the audio in real time. 
3. Convert the yaw to a value between -1 and 1. 
  - If yaw = 45º | x_pos= -1 (Left)
  - If yaw = 0º | x_pos = 0 (Center or Front)
  - If yaw = 45º | x_pos = 1 (Right)
4. Calculate the volume of each channel, by default the channels have a minimum of 0.1, to avoid total silicon. 
  - Left: 
    - If x_pos = -1: The left volume will be louder. 
  - Right: 
    - If x_pos = 1: The volume will be louder on the right. 
5. Smooth the volume transition using **smooth_transition**.
6. Apply the volumes with **set_audio_sink_volume** in pipewire.
8. Wait 2ms to update with minimum latency. 
```python
def change_audio_channels_based_on_head_movement():
    """Changes audio channels in real time based on head movement."""
    global smooth_left_volume, smooth_right_volume

    current_sink_id = get_current_audio_sink_id()

    while True:
        yaw = current_yaw

        # Map yaw from -45 to 45 degrees to a range of -1 to 1
        x_pos = max(-1, min(1, yaw / 45))

        # Compute volumes in a non-linear way for a more realistic effect
        target_left_volume = max(0.1, (1 - x_pos) / 2)
        target_right_volume = max(0.1, (1 + x_pos) / 2)

        # Fast smoothing
        smooth_left_volume = smooth_transition(smooth_left_volume, target_left_volume)
        smooth_right_volume = smooth_transition(smooth_right_volume, target_right_volume)

        # Apply rapid changes
        set_audio_sink_volume(current_sink_id, smooth_left_volume, smooth_right_volume)

        time.sleep(0.002)  # Low latency for near-instantaneous changes
```
## Main.py 
Initialize global variables 
```python
global_movimiento_yaw = "Center"
global_movimiento_pitch = "Center"
global_yaw = 0.0
global_pitch = 0.0
```
Function `get_current_volume`: Retrieves the system's current volume
```python
def get_current_volume():
    try:
        result = subprocess.run(["wpctl", "get-volume", "@DEFAULT_AUDIO_SINK@"], capture_output=True, text=True)
        if result.returncode == 0:
            volume_str = result.stdout.strip().split(" ")[1]  
            return float(volume_str)  
    except Exception as e:
        print(f"Error retrieving volume: {e}")
    return 0.8  # Default volume if the retrieval fails
```
Function `set_volume`: Restores the original volume when the program exits
```python
def set_volume(volume):
    try:
        subprocess.run(["wpctl", "set-volume", "@DEFAULT_AUDIO_SINK@", str(volume)], check=True)
        print(f"Volume restored to {volume}")
    except Exception as e:
        print(f"Error restoring volume: {e}")
```
The function **update_movement_variables:** updates the global variables with the head orientation
```python
def update_movement_variables(yaw, pitch, movimiento_yaw, movimiento_pitch):
    global global_movimiento_yaw, global_movimiento_pitch, global_yaw, global_pitch
    global_movimiento_yaw = movimiento_yaw
    global_movimiento_pitch = movimiento_pitch
    global_yaw = yaw
    global_pitch = pitch
    audio.update_audio_values(yaw, pitch)
```
The function **facetracker_wrapper**: Calls `facetracker()` and passes `update_movement_variables` as a callback.  
```python
def facetracker_wrapper():
    facetracker(update_movement_variables)
```

Save the original volume before modifying it
```python
original_volume = get_current_volume()  
```
Run face tracking in a thread so as not to block the program 
```python
tracker_thread = threading.Thread(target=facetracker_wrapper)
    tracker_thread.daemon = True
    tracker_thread.start()
```
Run audio control on another thread 
```python
audio_thread = threading.Thread(target=audio.change_audio_channels_based_on_head_movement)
    audio_thread.daemon = True
    audio_thread.start()
```
Displays yaw and pitch values on the terminal every 0.5s  
```python
try:
        while True:
            print(f"Main - Yaw: {global_yaw:.2f} degrees, Pitch: {global_pitch:.2f} degrees, Movement Yaw: {global_movimiento_yaw}, Movement Pitch: {global_movimiento_pitch}")
            time.sleep(0.5)
```
Detect keystroke **CRTL + C** to exit and restore original volume
```python
except KeyboardInterrupt:
        print("\nProgram terminated by user.")
        print("Restoring original volume...")
        set_volume(original_volume)
```

# Español - Spanish 
Es un sistema de audio envolvente que posiciona el audio segun donde mire la cabeza del usuario, usando datos de la camara en tiempo real 
 
## Track.py
Abrimos la camara
```python
cap = cv2.VideoCapture(0)
    if not cap.isOpened():
        print("Error: Could not open the camera.")
        return
```
Inicializamos y cargamos los modelos de dlib
```python
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat")

if predictor is None:
        print("Error: Could not load the landmark predictor.")
        cap.release()
        return
```
Inicializamos las variables 
```python
prev_yaw = None
prev_pitch = None
movimiento_yaw = "Center"
movimiento_pitch = "Center"
```
Detecta caras usando la imagen de la camara en escala de grises
```python
faces = detector(gray, 1)
```
Encuentra los puntos clave del rostro
```python
landmarks = predictor(gray, face)
```
Extra puntos especificos, ojos y punta de la nariz
```pyhton
left_eye_left_corner = (landmarks.part(36).x, landmarks.part(36).y)
left_eye_right_corner = (landmarks.part(39).x, landmarks.part(39).y)
right_eye_left_corner = (landmarks.part(42).x, landmarks.part(42).y)
right_eye_right_corner = (landmarks.part(45).x, landmarks.part(45).y)
nose_tip = (landmarks.part(30).x, landmarks.part(30).y)
```
Calcula el centro de los ojos, usando el promedio de las cordenadas de las esquinas
```python
eyes_center_x = (left_eye_left_corner[0] + left_eye_right_corner[0] + right_eye_left_corner[0] + right_eye_right_corner[0]) // 4
eyes_center_y = (left_eye_left_corner[1] + left_eye_right_corner[1] + right_eye_left_corner[1] + right_eye_right_corner[1]) // 4
eyes_center = (eyes_center_x, eyes_center_y)
```
**Calcula los angulos de inclinacion de la cabeza**
 ```python
 yaw = math.atan2(nose_tip[0] - eyes_center[0], nose_tip[1] - eyes_center[1])
 yaw = math.degrees(yaw)


pitch = math.atan2(nose_tip[1] - eyes_center[1], 1)
pitch = math.degrees(pitch)
```
Detecta cambios en la cabeza, compara el yaw y el pitch actuales con los valores anteriores
- Si cambia el yaw significa que la cabeza giro a izquierda o derecha 
    - Pitch > 5: derecha 
    - Pitch <-5: Izquierda
- Si cambia el pith significa que la cabeza se levanto o bajo 
    - Yaw > 5: Abajo
    - Yaw <-5: Arriba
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
Actualiza las variables de yaw y pith previos
```python
prev_yaw = yaw
            prev_pitch = pitch
```
Temporizador para evitar sobrecarga de la cpu
```python
        time.sleep(0.1)
```
Si se pulsa la tecla "q" el script se cierra, liberando la camara y eliminando ventanas abiertas de opencv
```python
if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    cap.release()
    cv2.destroyAllWindows()
```

## Audio.py 
Inicializamos las variables 
```python
current_yaw = 0.0
current_pitch = 0.0
sinkid = 0 
```
Ejecutamos el comando wpctl status en el sistema operativo para mostrar al usuario los sinks disponibles 
```python
command = "wpctl status | grep -A 5 'Sinks:'"
result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, universal_newlines=True)
```
Y mostramos su salida 
```python
if result.returncode == 0:
    print("Command output:\n", result.stdout)
else:
    print(f"Error executing the command: {result.stderr}")
```
Pedimos al usuario el sink ID y lo almacenamos en la variable sinkid 
```python
sinkid = input("Introduce sink id ")
```
La funcion update_audio_values, actualiza las variables globales con valores de orientacion de la cabeza 
```python
def update_audio_values(yaw, pitch):
    """Updates yaw and pitch values in the system."""
    global current_yaw, current_pitch
    current_yaw = yaw
    current_pitch = pitch
```
La funcion get_current_audio_sink_id, devuelve el ID del sink, pedido anteriormente al usuario 
```python
def get_current_audio_sink_id():
    """Returns the default audio sink ID."""
    return sinkid
```
La funcion set_audio_sink_volume, ajusta el volumen de los canales Izq y Dch usando pipewire 
- Usa pwcli para modificar el volumen de los canales en el dispositivo de salida (sink)
- Con try-except evitamos que el programa se detenga si ocurre un error 
```python
def set_audio_sink_volume(sink_id, left_volume, right_volume):
    try:
        command = f'pw-cli set-param {sink_id} Props {{"channelVolumes": [{left_volume:.6f}, {right_volume:.6f}]}}'
        subprocess.run(command, shell=True, check=True)
    except subprocess.CalledProcessError:
        pass  # Ignore errors to prevent crashes
```
La funcion smooth_transition, suaviza la transicion del volumen 
- Usa interpolacion lineal con un factor de suavizado 
```python
def smooth_transition(current_value, target_value, smoothing_factor=0.2):
    """Fast interpolation for more instantaneous changes."""
    return current_value + (target_value - current_value) * smoothing_factor
```
La funcion change_audio_channels_based_on_head_movement, cambia en tiempo real el balance de los canales de audio segun el movimiento de la cabeza (yaw)
1. Obtiene el ID del sink desde la funcion **get_current_audio_sink**
2. Crea un bucle para actualizar el audio en tiempo real 
3. Convierte el yaw en un valor entre -1 y 1 
  - Si el yaw = 45º | x_pos= -1 (Izquierda)
  - Si el yaw = 0º | x_pos = 0 (Centro o Frente)
  - Si el yaw = 45ª | x_pos = 1 (derecha)
4. Calcula el volumen de cada canal, por defecto los canales tienen un minimo de 0.1, para evitar silecio total 
  - Izquierda: 
    - Si x_pos = -1: El volumen izquierdo sera mas alto 
  - Derecha: 
    - Si X_pos = 1: El volumen sera mas alto a la derecha 
5. Suaviza la transicion del volumen usando **smooth_transition**
6. Aplica los volumenes con **set_audio_sink_volumen** en pipewire
8. Espera 2ms para actualizarse con la minima latencia 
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
Inicializa las variables globales 
```python
global_movimiento_yaw = "Center"
global_movimiento_pitch = "Center"
global_yaw = 0.0
global_pitch = 0.0
```
La funcion **get_current_volume**: Obtiene el volumen actual del sistema 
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
La funcion **set_volumen**: Restaura el volumen original cuando el programa finaliza 
```python
def set_volume(volume):
    try:
        subprocess.run(["wpctl", "set-volume", "@DEFAULT_AUDIO_SINK@", str(volume)], check=True)
        print(f"Volume restored to {volume}")
    except Exception as e:
        print(f"Error restoring volume: {e}")
```
La funcion **update_movement_variables:** Actualiza las variables globales con la orientacion de cabeza
```python
def update_movement_variables(yaw, pitch, movimiento_yaw, movimiento_pitch):
    global global_movimiento_yaw, global_movimiento_pitch, global_yaw, global_pitch
    global_movimiento_yaw = movimiento_yaw
    global_movimiento_pitch = movimiento_pitch
    global_yaw = yaw
    global_pitch = pitch
    audio.update_audio_values(yaw, pitch)
```
La funcion **facetracker_wrapper**: Llama a `facetracker()` y le pasa `update_movement_variables` como callback 
```python
def facetracker_wrapper():
    facetracker(update_movement_variables)
```

Guarda el volumen original antes de modificarlo
```python
original_volume = get_current_volume()  
```
Ejecuta el seguimiento facial en un hilo para no bloquear el programa 
```python
tracker_thread = threading.Thread(target=facetracker_wrapper)
    tracker_thread.daemon = True
    tracker_thread.start()
```
Ejecuta el control de audio en otro hilo 
```python
audio_thread = threading.Thread(target=audio.change_audio_channels_based_on_head_movement)
    audio_thread.daemon = True
    audio_thread.start()
```
Muestra los valores yaw y pitch en la terminal cada 0.5s 
```python
try:
        while True:
            print(f"Main - Yaw: {global_yaw:.2f} degrees, Pitch: {global_pitch:.2f} degrees, Movement Yaw: {global_movimiento_yaw}, Movement Pitch: {global_movimiento_pitch}")
            time.sleep(0.5)
```
Detecta la pulsacion de teclado **CRTL + C** para salir y restaura el volumen original 
```python
except KeyboardInterrupt:
        print("\nProgram terminated by user.")
        print("Restoring original volume...")
        set_volume(original_volume)
```

The entire application is contained within the `app.py` script. It is structured as a single class, `PotholeDetectorApp`, to encapsulate all the UI elements and processing logic.

### `PotholeDetectorApp` Class

#### `__init__(self, root)`
*   This is the constructor for the application.
*   It initializes all the UI widgets (buttons, labels, text boxes) using Tkinter and packs them into the main window.
*   It creates the embedded Matplotlib figure and canvas for the graph.
*   It loads the YOLOv8 model weights into memory.
*   **Crucially, it sets up the `on_closing` protocol handler to ensure a clean shutdown.**

#### `select_file(self)`
*   This method is triggered when the "Choose Image or Video" button is clicked.
*   It opens a native file dialog to let the user select a media file.
*   It calls `stop_video_playback()` to ensure any previous analysis is terminated.
*   It checks the file extension and launches either `process_image` or `process_video` in a new background thread.

#### `process_video(self)`
*   This is the main loop for video analysis.
*   It reads frames one by one from the `cv2.VideoCapture` object.
*   For each frame, it calls `run_tracking_on_frame()` to get the detections.
*   It schedules UI updates on the main thread using `root.after()` to avoid race conditions.
*   The loop continues until the video ends or the `stop_event` is signaled.

#### `run_tracking_on_frame(self, frame)`
*   This is the core logic function.
*   It calls `model.track(frame, persist=True)` to get detections with tracking IDs.
*   It iterates through the detected boxes, calculates the severity, and updates the `self.tracked_potholes` dictionary. This dictionary is the key to preventing duplicate counts.
*   It draws the final bounding boxes and labels on the frame before returning it.

#### `on_closing(self)`
*   This method is bound to the window's close ('X') button.
*   Its primary job is to ensure a graceful shutdown by calling `stop_video_playback()` and then `self.root.destroy()`. This prevents the application from hanging.

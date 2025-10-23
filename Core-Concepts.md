This project integrates several key computer vision and software engineering concepts to function correctly.

### 1. Object Detection with YOLOv8

**YOLO (You Only Look Once)** is a state-of-the-art, real-time object detection system. This project uses the YOLOv8 version, which is highly optimized for speed and accuracy. The model was trained on a custom dataset of pothole images to learn how to identify them.

### 2. Object Tracking

Simple frame-by-frame detection is insufficient for video analysis because it treats each frame as a separate image, leading to massive over-counting. To solve this, we use **object tracking**.

*   **How it Works:** The `model.track()` function uses an algorithm (like BoT-SORT) to assign a unique ID to each detected pothole. It then attempts to re-identify that same pothole in subsequent frames, even if its appearance changes slightly.
*   **Stateful Memory:** By storing the results in a dictionary keyed by the `track_id`, we maintain a "memory" of each unique pothole. A new pothole is only counted the first time its ID appears.

### 3. Severity Classification

The severity of a pothole is determined based on its **normalized bounding box area**.

*   **Normalization:** The area of the bounding box (width × height) is divided by the total area of the frame. This makes the severity classification independent of the camera's distance to the pothole. A large pothole far away will have a smaller pixel area but a similar normalized area to a small pothole up close.
*   **Thresholds:** Pre-defined thresholds in the `get_severity()` function classify this normalized area into 'Low', 'Medium', or 'High'.

### 4. Multithreading for Responsive GUIs

Running a deep learning model is computationally expensive and would freeze a Tkinter GUI if run on the main thread.

*   **Background Processing:** We run the entire `process_video` loop in a background **daemon thread**.
*   **UI Updates:** The background thread can't directly modify Tkinter widgets. Instead, it uses `root.after(0, ...)` to safely schedule UI updates (like displaying a new frame or updating text) to be executed by the main UI thread. This is the standard, thread-safe way to update a Tkinter GUI from a background task.

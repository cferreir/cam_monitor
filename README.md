# Python Monitoring Scripts

This repository contains three Python scripts for video monitoring, ranging from a basic motion detector to a full-featured security system with GPS and sonar.

## Scripts

This repository offers three scripts for different monitoring needs:

*   **`monitor.py`**: A simple, single-camera motion detection script.
*   **`monitor_camera.py`**: A more advanced version with GPS and sonar, using threading.
*   **`monitor_master.py`**: The most robust version, using multiprocessing for stability.

## Installation

To use these scripts, you need to install the required Python packages. You can install them using `pip`:

```bash
pip install opencv-python imutils RPi.GPIO requests
```

**Note:** `RPi.GPIO` is only required for `monitor_camera.py` and `monitor_master.py` and can only be installed on a Raspberry Pi.

## Usage

Choose the script that best fits your needs:

*   For a simple setup on a desktop or laptop, use `monitor.py`.
*   For a more complex setup on a Raspberry Pi with GPS and sonar, use `monitor_master.py` for the best performance and stability. `monitor_camera.py` is also an option but uses threading instead of multiprocessing.

---

### `monitor.py`

This is a basic motion detection script that uses your computer's webcam. When motion is detected, it saves a series of images.

**Features:**

*   Detects motion using a connected webcam.
*   Saves images when motion is detected.
*   Logs events to `monitor.log`.

**Dependencies:**

*   `opencv-python`
*   `imutils`

**How to Run:**

1.  Make sure you have a webcam connected.
2.  Run the script from your terminal:

    ```bash
    python monitor.py
    ```

### `monitor_camera.py`

This script is an enhanced version of `monitor.py` that adds support for GPS and sonar distance sensors. It's designed for use with a Raspberry Pi.

**Features:**

*   All features of `monitor.py`.
*   Integrates GPS to get the location of the device.
*   Uses a sonar sensor for distance measurement.
*   Uses threading to handle the camera, GPS, and sonar concurrently.
*   Fetches the address of the location using the Google Maps Geocoding API.

**Dependencies:**

*   `opencv-python`
*   `imutils`
*   `requests`
*   `RPi.GPIO` (Raspberry Pi only)

**Hardware Setup:**

*   A Raspberry Pi.
*   A webcam.
*   A GPS module connected to the Raspberry Pi.
*   An HC-SR04 sonar sensor connected to the GPIO pins.

**How to Run:**

1.  Connect the hardware to your Raspberry Pi.
2.  Run the script:

    ```bash
    python monitor_camera.py
    ```

### `monitor_master.py`

This is the most advanced script in the repository. It uses multiprocessing to run the camera, GPS, and sonar functionalities in separate, independent processes. This approach provides better performance and stability than threading, making it the recommended choice for a full-featured security system.

**Features:**

*   All features of `monitor_camera.py`.
*   Uses multiprocessing for improved stability and performance.
*   Communicates between processes using queues.

**Dependencies:**

*   `opencv-python`
*   `imutils`
*   `requests`
*   `RPi.GPIO` (Raspberry Pi only)

**Hardware Setup:**

*   Same as `monitor_camera.py`.

**How to Run:**

1.  Connect the hardware to your Raspberry Pi.
2.  Run the script:

    ```bash
    python monitor_master.py
    ```

---

# Face-Based Attendance System using Python and OpenCV

[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)                 
[![Python 3.9](https://img.shields.io/badge/python-3.9-blue.svg)](https://www.python.org/downloads/release/python-390/) 

This project uses a webcam to recognize faces and automatically logs attendance into a `.csv` file.

## 🚀 Setup Instructions

Follow these simple steps to get the project running on your laptop:

1. **Install Python**: For maximum compatibility with all libraries on Windows, **Python 3.9** is highly recommended. Download it from [python.org](https://www.python.org/downloads/release/python-3913/). During installation, be absolutely sure to check the box that says **"Add Python to PATH"**.
2. **Download the Code**: Clone or download this project folder to your computer and extract it.
3. **Open Terminal/Command Prompt**: Open a terminal and navigate to the project directory where you saved the files.
4. **Create a Virtual Environment**: It is highly recommended to use a virtual environment to keep the project dependencies isolated. Run this command:
   ```bash
   python -m venv venv
   ```
   Activate the virtual environment (for Windows):
   ```bash
   venv\Scripts\activate
   ```
   *(You should see `(venv)` appear at the beginning of your terminal prompt).*
5. **Install Required Libraries**: With the virtual environment activated, run the following command to install all necessary packages safely:
   ```bash
   pip install -r requirements.txt
   ```
6. **Prepare Folders**: The code expects a folder to save face photos. Create a folder named `TrainingImage` in the main project directory.
7. **Run the App**: Launch the application by running the main python script:
   ```bash
   python attendance.py
   ```

## 📖 How to Use

1. **Register a New Student**: Open the app and you will see the registration area. Enter a unique ID (e.g., numbers) and the Name of the student. 
2. **Capture Face Data**: Click the **"Take Images"** button. Your webcam will turn on and capture about 50 photos of your face to learn what you look like. These get saved in the `TrainingImage` folder.
3. **Train the Model**: Click the **"Train Images"** button. This teaches the AI model to recognize the face you just registered. Wait a few seconds for it to finish.
4. **Take Attendance**: Click on **"Automatic Attendance"**. Enter the Subject Name. The camera will open, recognize your face, and automatically mark you as present!
5. **View Records**: The system creates a `.csv` file inside the `Attendance` folder for every subject. You can view the records directly in the app by clicking the **"View Attendance"** button.

## 📸 Screenshots

### Main User Interface
<img src="Project Snap/1.PNG" width="600">

### Automatic Face Recognition in Action
<img src="Project Snap/Screenshot (91).png" width="600">

### Tabular Attendance Record
<img src="Project Snap/7.PNG" width="600">

# Make-up filter
A real-time virtual makeup try-on application built with MediaPipe, OpenCV, and Streamlit. The app uses your webcam to detect facial landmarks and applies makeup effects live — no photo uploads needed.

# Main features: 
- Real-time processing via webcam stream using streamlit-webrtc
- Lip color — choose from preset shades and adjust intensity
- Blush — apply blush to cheek regions with customizable color and strength
- Eyebrow tinting — recolor eyebrows with adjustable intensity
- Toggle on/off — enable or disable all makeup effects with a single checkbox
- Mirrored view — frame is flipped horizontally for a natural mirror experience

# How it works:
1. The webcam stream is captured and passed frame-by-frame to MakeupProcessor
2. FaceLandmarkDetector (MediaPipe Face Mesh) detects facial landmarks in each frame
3. apply_makeup() uses the detected landmarks to precisely target facial regions (lips, cheeks, eyebrows) and applies color via alpha blending and HSV color transformation
4. The processed frame is rendered back to the stream in real time

# How to run?
docker build -t makeup-app .
docker run -p 8501:8501 makeup-app

# Authors:
Developed as part of the Robotski vid (Robotics Vision) course at FERIT Osijek, academic year 2025/26.

Ivona Pranjić, Marta Dasović, Katarina Rukavina & Marina Nedić

Mentor: dr.sc. Petra Pejić

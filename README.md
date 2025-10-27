# jetson-nano-number-plate-detection-
# 🚗 Indian ALPR System on NVIDIA Jetson Nano

A real time Automatic License Plate Recognition system built using NVIDIA DeepStream and TAO Toolkit.  
Developed during my internship.

## Features
- Detects vehicles and number plates from video or live feed
- Extracts license plate text using OCR
- Saves vehicle data (timestamp, plate, image)
- Designed for Indian traffic scenarios

## Architecture
Vehicle Detection → Plate Detection → Plate Recognition → Data Storage → Challan Generation

## Tech Stack
- NVIDIA Jetson Nano
- DeepStream SDK 7.0
- TAO Toolkit
- Python, OpenCV
- PostgreSQL (optional for data logging)

## Results
- Accuracy: ~95% on daylight traffic footage
- FPS: ~20–25 on Jetson Nano (optimized)
- Output: Annotated video + CSV data of detected plates

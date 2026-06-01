# TrumpyBear System Summary

TrumpyBear is a sophisticated, snarky, and multi-component IoT security and entertainment system. It integrates computer vision, speech processing, robotics, and home automation into a cohesive (albeit complex) performance-oriented burglar alarm and interactive companion.

## System Architecture

The system is built on a distributed architecture where multiple specialized nodes communicate primarily via **MQTT** (using the Homie convention). 

### Core Components

1.  **TrumpyBear (Core):**
    *   **Hardware:** Raspberry Pi 4 (8GB recommended) with a 10" HDMI Touch Screen, camera, and microphone.
    *   **Software:** A complex state machine (`trumpy.py`) managing different modes: *Mean* (burglar/interaction), *Register* (adding trusted faces), and *Tame* (idle).
    *   **Responsibilities:** Orchestrates the overall behavior, manages local interactions, and bridges to Hubitat.

2.  **Voice Interaction (STT, TTS & LLM):**
    *   **GLaDOS TTS:** A neural network-based TTS engine providing the snarky voice of GLaDOS.
    *   **Whisper STT:** A state-of-the-art speech-to-text engine for processing user voice commands.
    *   **Chatbot (LLM):** An **Ollama-based** chatbot integrated into the system (via `mqttaudio/Chatbot.py`) for managing conversational context and generating responses.
    *   **Mycroft/Bridge:** Historically used Mycroft for voice assistant capabilities, now transitioning/integrating with custom STT/TTS and LLM solutions.

3.  **Vision & Tracking:**
    *   **Face Recognition:** Handled by **Frigate**, which provides person detection and facial recognition. It integrates with the system via HTTP (for latest images) and MQTT (for recognition events).
    *   **ZMQ Tracker:** Captures camera frames and identifies person shapes. It broadcasts bounding boxes via MQTT for the turrets to track.
    *   **Mjpeg Stream:** Can provide a visual stream with bounding boxes for monitoring.

4.  **Defenses (Laser Turrets):**
    *   **Hardware:** Raspberry Pi Zero W controlling PCA9685 servo drivers and laser diodes.
    *   **Functionality:** Tracks person shapes identified by the Tracker, aiming lasers at the target. Supports patterns like "zigzag" and "crosshair."

5.  **Home Automation Integration (Hubitat):**
    *   **MQTT Bridge:** Communicates with a Hubitat Elevation hub.
    *   **Functionality:** TrumpyBear acts as a motion sensor and TTS device for Hubitat. Hubitat, in turn, can trigger "Alarm" states, control lighting, and manage AV equipment (Harmony/Yamaha) as part of the "performance."

6. **Login Panel (`tblogin`):**
    *   A GUI application (written in Python using Tkinter) running on the 10" touch screen.
    *   Allows for facial-recognition-based login to "arm/disarm" the system and manual control of turrets for testing.

7.  **Support Components:**
    *   **Ranger:** An ESP32-based ultrasonic sensor used to guide subjects to the optimal distance for facial recognition.
    *   **Chimes/Siren/TTS Players:** Distributed Python processes (on various nodes like Kodi or Mac Mini) that play audio files or TTS messages on demand.

## Communication & Logic

*   **MQTT:** The central nervous system. All components publish their status and listen for commands on specific topics.
*   **State Management:** While largely event-driven, `trumpy.py` maintains the high-level mode, while Hubitat manages the broader "home state" (Away, Night, Cleaning).
*   **Performance Art:** The system is designed not just for security, but for a "performance" involving lights, sound, lasers, and snarky dialogue.

## Key Repositories/Directories

*   `../trumpybear`: Core logic and documentation.
*   `../tblogin`: Touch screen login panel.
*   `../mqttaudio`: Distributed audio playback and TTS.
*   `../turret`: Laser turret control code.
*   `../glados-tts`: Neural TTS engine.
*   `../whisper`: Speech-to-text engine.
*   `../zmqtracker`: Image processing and person tracking.
*   `../kodi`: Distributed Kodi player for doorbell stream and alerts.

---
*Summary generated on: 2026-05-19*

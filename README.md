# UR5e Voice Control System 

This project is a ROS-based voice control system for the UR5e robotic arm. It enables users to control the robot using natural voice commands through a modular pipeline architecture.

---

## System Overview

The system consists of multiple ROS nodes:

1. Audio capture
2. Speech-to-text conversion
3. Natural language understanding (NLU)
4. Command mapping
5. Robot execution (UR5e + gripper)
6. Text-to-speech feedback
7. GUI monitoring tools

---

## Key Features

- Voice command control for UR5e robot arm
- Natural language command parsing
- Motion execution via MoveIt / UR driver
- Gripper control support
- Audio feedback (TTS & beep)
- Logging system for debugging and dataset collection
- GUI tools for monitoring speech and audio

---

## Node Structure

- `audio_receiver_node.py` → Capture microphone input
- `speech_to_text_node.py` → Convert speech to text
- `nlu_parser_node.py` → Extract intent from text
- `ur5_cmd_mapper_node.py` → Convert intent to robot commands
- `ur5_executor_node.py` → Execute robot motion
- `gripper_bridge_node.py` → Control gripper hardware
- `tts_node_gtts.py` → Robot speech response
- `dialog_fsm_node.py` → Dialogue state machine
- `voice_logger_node.py` → Logging system
- `control_position_node.py` → Position control
- `audio_monitor_gui.py` → Audio monitoring GUI
- `speech_gui_node.py` → Speech display GUI
- `beep_node.py` → Audio notification system

---

## Workflow

Voice Input → Speech-to-Text → NLU Parser → Command Mapper → UR5 Executor → Robot Action + Feedback

---

## Requirements

- ROS2 (Foxy / Humble recommended)
- Python 3.8+
- MoveIt2
- UR Robot Driver
- gTTS / speech recognition library

---

## Author

UR5e Voice Control Research Project

# minecraft-tts-video
The project directory for the Minecraft TTS Video system.

## Directory Structure


### Directory Overview

- `main.py`: Main entry point of the system.
- `config/`: Contains configuration files.
  - `__init__.py`: Initialization file for the config module.
  - `settings.yaml`: YAML configuration for the settings.
  - `mineRL_config.json`: JSON configuration for the MineRL setup.
- `voice_processing/`: Handles text-to-speech (TTS) and voice recording/analyzing.
  - `__init__.py`: Initialization file for the voice processing module.
  - `tts_generator.py`: Generates TTS audio.
  - `voice_recorder.py`: Records voice input.
  - `voice_analyzer.py`: Analyzes recorded voice.
- `nlp_processing/`: Handles natural language processing (NLP).
  - `__init__.py`: Initialization file for the NLP processing module.
  - `text_analyzer.py`: Analyzes the text for processing.
  - `action_extractor.py`: Extracts actions from text.
- `minecraft_agent/`: Manages Minecraft environment and agent actions.
  - `__init__.py`: Initialization file for the Minecraft agent module.
  - `env_manager.py`: Manages the Minecraft environment.
  - `action_executor.py`: Executes actions within Minecraft.
  - `gameplay_recorder.py`: Records gameplay events.
- `video_processing/`: Handles video composition and subtitle management.
  - `__init__.py`: Initialization file for the video processing module.
  - `video_composer.py`: Composes the video.
  - `subtitle_manager.py`: Manages subtitles for the video.
- `utils/`: Contains utility scripts for audio and video processing.
  - `__init__.py`: Initialization file for the utils module.
  - `audio_tools.py`: Utilities for audio processing.
  - `video_tools.py`: Utilities for video processing.
- `requirements.txt`: List of required Python packages for the project.

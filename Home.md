Welcome to the minecraft-tts-video wiki!

Project Structure 
minecraft-tts-video/
├── main.py
├── config/
│   ├── __init__.py
│   ├── settings.yaml
│   └── mineRL_config.json
├── voice_processing/
│   ├── __init__.py
│   ├── tts_generator.py
│   ├── voice_recorder.py
│   └── voice_analyzer.py
├── nlp_processing/
│   ├── __init__.py
│   ├── text_analyzer.py
│   └── action_extractor.py
├── minecraft_agent/
│   ├── __init__.py
│   ├── env_manager.py
│   ├── action_executor.py
│   └── gameplay_recorder.py
├── video_processing/
│   ├── __init__.py
│   ├── video_composer.py
│   └── subtitle_manager.py
├── utils/
│   ├── __init__.py
│   ├── audio_tools.py
│   └── video_tools.py
└── requirements.txt
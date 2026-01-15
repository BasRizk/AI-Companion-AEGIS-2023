# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Traveller** (formerly Eva) is a voice-activated digital assistant for NASA-SUITs Challenge, designed to run on Microsoft HoloLens 2 in mixed reality environments for astronaut support. This is a **SocketIO-based server** that processes voice commands through a multi-stage pipeline involving wake word detection, speech-to-text, dialogue management (RASA), and text-to-speech.

The system is part of Team AEGIS's ongoing NASA-SUITs Challenge efforts (USC with UCBerkley 2023, USC with UA 2022).

## Development Commands

### Environment Setup
```bash
# Create Python 3.9 virtual environment
conda create -n senva python=3.9
conda activate senva

# Install system dependencies (Ubuntu 22.04)
sudo apt-get install libcairo2-dev pulseaudio portaudio19-dev libgirepository1.0-dev libespeak-dev sox ffmpeg gstreamer-1.0

# Install Python dependencies
pip install -r requirements.txt
```

### Running the System
```bash
# Start the main server (default port 4000)
python server.py

# Run with custom options
python server.py --port 4000 --name "Traveller" --cpu False --verbose True

# In a separate terminal: Start RASA action server (required for bot functionality)
rasa run actions

# Run test client
python client/python/client.py
```

### Server Command-Line Arguments
- `--port`: Port number (default: 4000)
- `--name`: Assistant name (default: "Traveller")
- `--cpu`: Use CPU instead of GPU (default: False)
- `--shutdown_bot`: Disable bot controller for testing (default: True)
- `--debug`: Debug mode (default: False)
- `--verbose`: Verbose logging (default: False)
- `--log`: Enable Flask/SocketIO logging (default: False)
- `--flask_secret_key`: Flask secret key (default: "secret!")

## Architecture Overview

### System Flow
```
Client (HoloLens/Python)
    ↕️ SocketIO over Flask
Server (server.py)
    ↓
AssistantController (assistant_controller.py)
    ├─→ WakeUpVoiceDetector (stt/wakeup_word_detector.py)
    │   └─→ HFAudioClassificationEndpoint (MIT/ast-finetuned-speech-commands-v2)
    ├─→ STTController (stt/stt_controller.py)
    │   ├─→ SileroVAD (Voice Activity Detection)
    │   └─→ WhisperEndpoint (faster-whisper-tiny)
    ├─→ BotController (bot/bot_controller.py)
    │   ├─→ RASA Agent (NLU + Dialogue Management)
    │   └─→ EgressProcedure (bot/procedures/)
    └─→ TTSController (tts/tts_controller.py)
        └─→ pyttsx3 engine
```

### Key Components

#### 1. **SocketIO Server** ([server.py](server.py))
- Implements `DigitalAssistant` namespace handling client connections
- Background task (`bg_responding_task`) continuously processes wake word detection and procedural steps
- Main event handlers:
  - `on_stream_audio`: Receives audio stream from client
  - `on_stream_text`: Accepts text commands directly (bypassing STT)
  - `on_read_tts`: Generates TTS audio for reading data values
  - `on_update_world_state`: Updates world state from client

#### 2. **AssistantController** ([assistant_controller.py](assistant_controller.py))
Orchestrates the entire pipeline:
- **Wake Word Detection**: Uses HuggingFace audio classifier to detect wake word before activating STT
- **Audio Stream Management**: Maintains `session_audio_buffer` and `command_audio_buffer` as AudioPacket objects
- **State Machine**: Tracks `_is_awake` state to toggle between wake word detection and active listening
- **Sample Tagging Mode**: Special mode for geology sampling scenarios where speech is terminated by "over" keyword

#### 3. **STTController** ([stt/stt_controller.py](stt/stt_controller.py))
- **VAD (Voice Activity Detection)**: Uses SileroVAD to detect speech vs silence
- **Streaming Architecture**: Feeds audio packets through DataBuffer to handle proper frame sizes (512*4 bytes default)
- **Silence Detection**: Waits for configurable silence threshold (300ms default) after speech to trigger transcription
- **Model**: Uses faster-whisper-tiny (guillaumekln/faster-whisper-tiny) for low-latency transcription

#### 4. **BotController** ([bot/bot_controller.py](bot/bot_controller.py))
- **RASA Integration**: Loads RASA agent from pre-trained model (`models/rasa-model/20230521-172806.tar.gz`)
- **Action Server**: Communicates with RASA action server at `http://localhost:5055/webhook`
- **Custom Commands**: Parses RASA responses to extract commands with `target`, `action`, and `additionalInfo` fields
- **EgressProcedure**: Manages UIA (Upper Torso Assembly) egress checklist procedure with hierarchical steps and prerequisites

#### 5. **TTSController** ([tts/tts_controller.py](tts/tts_controller.py))
- Uses pyttsx3 engine (voice_id=10, rate=140)
- Supports reading numerical data with inflect for number-to-word conversion
- Generates audio files in `blackbox/generated-audio/`

#### 6. **StorageManager** ([storage_manager.py](storage_manager.py))
Singleton managing background file I/O:
- Audio logging in `blackbox/sample-audio-binary/`
- Session logs in `blackbox/logs/`
- World state in `blackbox/world-state/`
- Thread pool for async file operations

### Audio Processing Details

**AudioPacket** ([stt/audio_packet.py](stt/audio_packet.py)):
- Wrapper for audio bytes with metadata (timestamp, sample_rate=16000)
- Supports addition (`+`) for concatenation
- Provides `.float` property for numpy array conversion

**DataBuffer** ([stt/data_buffer.py](stt/data_buffer.py)):
- Thread-safe queue for audio packets
- Accumulates packets until reaching specified frame_size
- Custom `Empty` exception when insufficient data

**WakeUpVoiceDetector** ([stt/wakeup_word_detector.py](stt/wakeup_word_detector.py)):
- Streams audio in 2-second chunks with 0.25s stream chunk size
- Uses sliding window with stride for continuous detection
- Default model: `MIT/ast-finetuned-speech-commands-v2` with 0.7 probability threshold

### RASA Bot Configuration

**Domain** ([bot/domain.yml](bot/domain.yml)):
- **Intents**: Navigation (long/short range, waypoints), panel control, vitals reading, egress procedure, rover control
- **Entities**: panel, switch, feature
- **Slots**: panel type, waypoint_type, nav_target, egress_procedure state, vitals_type
- **Actions**: Defined in [bot/actions/actions.py](bot/actions/actions.py) and [bot/actions/uia_actions.py](bot/actions/uia_actions.py)

**Training Data**: Located in `bot/data/` with separate YAML files for:
- `navigation.yml`: Navigation commands
- `panels.yml`: UI panel controls
- `vitals.yml`: Health/suit monitoring
- `uia.yml`: UIA egress procedure
- `waypoint.yml`: Waypoint management
- `rover.yml`: Rover commands
- `spectrometry.yml`: Spectrometry controls

**Procedures** ([bot/procedures/](bot/procedures/)):
- `BotProcedure`: Abstract base class for multi-step procedures
- `EgressProcedure`: 10-step UIA egress checklist with prerequisites and substeps

## Important Implementation Details

### Communication Protocol
The client-server protocol follows this pattern:
1. Client continuously streams audio to `stream-wakeup`
2. Server emits `wake_up` when wake word detected
3. Client switches to streaming to `stream-audio`
4. Server emits `stt_response` with transcription
5. Server emits `bot_response` with parsed command JSON
6. Server emits `bot_voice` with TTS audio bytes
7. Client plays audio and returns to step 1 (emit on `reset-audio-stream`)

### Bot Response Format
```json
{
  "text": ["Human readable response text"],
  "commands": [
    {
      "target": "UIA|panel|navigation|etc",
      "action": "open|close|start|next_step|etc",
      "additionalInfo": ["step_id", "target_component"]
    }
  ]
}
```

### Critical Threading Considerations
- `AssistantController` operations guarded by multiprocessing.Lock in server
- `STTController` has internal Lock for audio buffer processing
- `StorageManager` uses thread pool for async file I/O
- Background task (`bg_responding_task`) runs continuously with 0.2s sleep intervals

### Model Paths and Dependencies
- **RASA Model**: `models/rasa-model/20230521-172806.tar.gz`
- **DeepSpeech Model** (legacy): `models/ds-model/`
- **Porcupine Wake Word** (legacy): `models/pvprocupine/`
- **Current STT**: faster-whisper (downloaded via Hugging Face)
- **Current Wake Word**: MIT AST audio classifier (downloaded via Hugging Face)

### Environment Variables
- `CUDA_VISIBLE_DEVICES="-1"`: Force CPU mode when `--cpu True`

## Testing and Debugging

### Test Files
- [test_sound_stream.py](test_sound_stream.py): Audio streaming tests
- [client/python/client.py](client/python/client.py): Reference client implementation

### Debug Output
- Set `--verbose True` for detailed STT processing logs
- Set `--debug True` for additional debug output
- Check `blackbox/logs/` for session logs
- Audio recordings saved to `blackbox/sample-audio-binary/`

### Common Issues
1. **RASA not responding**: Ensure `rasa run actions` is running on port 5055
2. **No wake word detection**: Check GPU availability, model downloads to cache
3. **Audio quality issues**: Verify 16kHz sample rate, check microphone exclusivity
4. **Network connection**: Ensure client and server on same WiFi, firewall disabled for Python

## File Structure Notes
- `bot/`: RASA configuration, training data, custom actions, procedures
- `stt/`: Speech-to-text pipeline (VAD, endpoints, wake word detection)
- `tts/`: Text-to-speech controller
- `client/python/`: Python client implementation
- `models/`: Pre-trained models (RASA, legacy DeepSpeech/Porcupine)
- `memory/`: World state management
- `utils/`: Utility functions
- `visual_processor/`: (Placeholder for future image processing)
- `debug-and-drafts/`: Development artifacts and archived code
- `blackbox/`: Runtime data storage (logs, audio, images, world state)

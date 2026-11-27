\# Meet2Notes – AI Meeting Intelligence



\*\*An open-source, self-hosted AI meeting assistant for Windows, macOS, and Linux.\*\*



Meet2Notes captures microphone and system audio, imports existing recordings, generates meeting transcripts, identifies speakers, and transforms conversations into searchable, structured meeting notes.



Designed around privacy and local AI processing, Meet2Notes keeps recordings, transcripts, model files, and application data under the user's control.



\## Overview



Meet2Notes is a private, local-first alternative to commercial AI meeting assistants such as Granola, Fireflies.ai, Fathom, and Otter.ai.



It is also an open-source alternative to Meetily for individuals and teams who want self-hosted meeting transcription, speaker diarization, and AI-generated meeting notes without surrendering control of their recordings.



\*\*Official Website:\*\* https://meet2notes.eu



\## Key Features



\### 1. Audio Recording and Import

\- Capture microphone audio.

\- Capture system audio.

\- Record both sides of video calls using microphone and system audio together.

\- Import existing audio and video recordings.

\- Support different audio capture configurations across operating systems.



\### 2. AI-Powered Transcription

\- Generate live meeting transcripts.

\- Produce high-quality final transcripts.

\- Support configurable transcription engines.

\- Process imported meeting recordings.



\### 3. Speaker Identification

\- Separate different speakers using speaker diarization.

\- Recognize speakers using saved voice matching.

\- Organize transcripts by speaker.



\### 4. Intelligent Meeting Notes

\- Transform conversations into structured meeting notes.

\- Generate searchable meeting content.

\- Extract useful information from recorded discussions.



\### 5. Local-First AI Processing

\- Keep recordings under user control.

\- Store transcripts and application data locally.

\- Manage model files locally.

\- Support modular AI processing components.



\## Supported Platforms



Meet2Notes is designed for:



\- Windows

\- macOS

\- Linux



For video calls, select \*\*Microphone + System Audio\*\* together to capture both sides of the conversation.



Refer to the audio capture setup guide for:

\- Windows loopback audio.

\- Linux monitor inputs.

\- macOS virtual audio inputs.



\## Modular AI Architecture



The processing pipeline is intentionally modular.



Each processing stage operates independently and has its own model selection, settings, lifecycle, and worker.



The main processing components include:



| Component | Responsibility |

|---|---|

| Transcription | Converts audio into text |

| Diarization | Separates different speakers |

| Saved-Voice Matching | Matches speakers with saved voice profiles |

| Analysis | Converts conversations into structured meeting notes |



The architecture is not tied to a single transcription engine or language model.



Supported transcription technologies include:



\- Faster Whisper

\- Sherpa-ONNX



This modular design makes it possible to configure and manage different AI processing components independently.



\## Processing Workflow



```mermaid

flowchart TD

&#x20;   A\[Meeting Recording] --> B\[Audio Capture or Import]

&#x20;   B --> C\[Audio Processing]

&#x20;   C --> D\[Transcription]

&#x20;   C --> E\[Speaker Diarization]

&#x20;   E --> F\[Saved-Voice Matching]

&#x20;   D --> G\[Meeting Analysis]

&#x20;   F --> G

&#x20;   G --> H\[Structured Meeting Notes]

&#x20;   H --> I\[Searchable Meeting History]

```



\## Privacy and Security



Meet2Notes follows a local-first approach to meeting intelligence.



\- Recordings remain under user control.

\- Transcripts remain under user control.

\- Model files are managed locally.

\- Application data remains under user control.

\- Users can configure their AI processing components.



This approach is designed for people and teams who value privacy and control over their meeting data.



\## Audio Capture Setup



To capture both participants and system audio during a video call, enable:



\*\*Microphone + System Audio\*\*



Audio input configuration depends on the operating system.



| Operating System | Audio Capture Method |

|---|---|

| Windows | Loopback audio |

| Linux | Monitor inputs |

| macOS | Virtual audio inputs |



Consult the official audio capture setup guide for platform-specific instructions.



\## Important Notice



Back up important recordings and obtain all required consent before recording a conversation.



\## Official Links



\- Website: https://meet2notes.eu

\- GitHub: Add your repository URL here



\## License



Add the project's applicable open-source license here.



\---



\*\*Meet2Notes – Your meetings, your data, your control.\*\*


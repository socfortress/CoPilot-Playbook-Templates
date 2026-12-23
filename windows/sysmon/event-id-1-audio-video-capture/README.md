# Event ID 1 audio video capture

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: microphone and webcam capture with ffmpeg, recorders or capture APIs** (`windows-sysmon-1-audio-video-capture.json`): Use it on a Sysmon process creation alert (event 1) for audio or video capture: ffmpeg -f dshow, VLC reading dshow://, a scripted Sound Recorder, CommandCam, or PowerShell or C# calling waveIn, mciSendString record, avicap32 or DirectShow.
<!-- windows-attack-playbooks:end -->

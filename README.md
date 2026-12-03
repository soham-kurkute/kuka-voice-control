# Voice control of a KUKA KR4 R600 industrial robot (simulation)

Jog a six-axis **KUKA KR4 R600** by spoken commands: activate with a wake word, choose the
coordinate frame (**World, Base, Axis, Tool/TCP**), set speed and motion type (**LIN / PTP**),
and move the robot in small, bounded steps. A **Tkinter** dashboard mirrors the system state
and gives keyboard and button fallbacks when speech recognition fails.

Scientific project, M.Sc. Mechatronics, Hochschule Ravensburg-Weingarten (RWU), summer
semester 2026. Runs against the **OpenGLRobot** simulator, which shares its control interface
with the physical KR4 R600.

## How it works

```
microphone --sounddevice--> 3 s audio --SpeechRecognition (Google Web Speech)--> text
   --> normalise (phonetic variants: "weld"/"whirl" -> "world", ...)
   --> parse (frame, direction, joint, speed, motion type)
   --> command queue --> robot thread --COM / ActiveX (win32com)--> OpenGLRobot
                                   \--> Tkinter dashboard (state, pose, joints, log)
```

* **Two threads.** The GUI thread stays responsive; a robot thread takes commands from a queue
  and executes them, so a slow recognition or a long move never freezes the interface.
* **Deterministic command mapping.** Free speech is reduced to a small, fixed vocabulary with
  synonyms ("forward" as well as "x plus"), so every recognised phrase maps to exactly one action.
* **Direct shortcuts.** Speed and motion type can be changed with one word in any mode.

### Operating modes

Speed: low / mid / high = 25 / 50 / 100 %. Motion type: lin / ptp. Both can be changed with one
word in any mode.

| Mode | What you can do |
|---|---|
| World | jog in +/-X, Y, Z ("forward", "left", "up", ...) |
| Base | "base 1" / "base 2", then jog in that frame |
| Axis | "a1" ... "a6", then "cw" / "acw" in fixed increments |
| TCP | "tool 1" (pen) / "tool 2" |

### Safety in the control logic

* **Activation gate:** no motion before the wake word "hello" / "hallo".
* **"halt" / "stop"** honoured in every mode.
* **Joint limits** checked before every rotation; the move is refused if it would exceed them.
* **Bounded, incremental motion:** every command moves a fixed small step, never a continuous move.
* **Required selections:** Base mode needs a base, Axis mode needs a joint before anything moves.
* **Defensive execution:** if the current pose cannot be read, the move is abandoned.

These are software safeguards validated in simulation. A real robot additionally needs
certified safety hardware (emergency-stop circuit, safe speed and workspace monitoring, guarding).

## Results

Repeated trials per command, quiet room, one near-field microphone, cloud recogniser.

* Most commands were recognised correctly in **50-80 %** of attempts and took **3-12 s** from
  utterance to robot action (3 s fixed recording window + network round-trip + motion).
* Four commands were weak: **world (41 %), forward / +x (38 %), backward / -x (35 %), speed (44 %)**.
  Short, one-syllable words and spoken axis letters ("x plus" heard as "explains") are the cause.
  Because they often need retries, they take **15-20 s**.
* Typed commands and buttons work every time, so the robot can always be operated.

### What would fix the weak commands

1. Extend the phonetic-variant tables with the observed mis-hearings.
2. Prefer natural words ("forward") over axis letters ("x plus").
3. Fuzzy matching (Levenshtein or Metaphone) instead of exact substring lookup.
4. Constrain recognition to the known command grammar, ideally with an **offline recogniser
   (Vosk or Whisper)**, which also removes the internet dependence and the network latency.
5. Voice-activity detection instead of a fixed 3 s recording window (saves about 1-2 s per command).

## Run it

Windows only (COM automation), with OpenGLRobot installed and the KR4 R600 project loaded.

```bash
pip install -r requirements.txt   # SpeechRecognition, sounddevice, numpy, pywin32
set OPENGLROBOT_XML=C:\path\to\OpenGLRobot\env\config\KR4_R600_Stud2.xml
python kuka_voice_control.py
```

Example session: "hello" (wake word, starts the simulator) -> "world" -> "high" (speed 100 %) -> "lin" -> "forward" -> "up" -> "home" -> "halt".

## Tech stack

Python 3, SpeechRecognition (Google Web Speech API), sounddevice, Tkinter, pywin32 (COM),
threading and queue, OpenGLRobot simulator, KUKA KR4 R600 kinematic model.

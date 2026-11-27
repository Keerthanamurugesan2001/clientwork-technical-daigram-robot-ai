# AI Companion Robot - Technical Flow Diagrams

Colours: green = start/end, orange = external API, grey dashed = out of scope, red dashed frame = background job.

---

## Diagram 1: System architecture

```mermaid
flowchart LR
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
classDef oos fill:#eee,stroke:#999,stroke-dasharray:5 3,color:#888
subgraph PH["PHONE - Kotlin app - TB1"]
 UI["Compose UI + robot face [M1]"]
 SVC["Foreground service mic+camera [M1]"]
 WW["Porcupine wake word + Silero VAD [M1]"]
 CAM["CameraX + blur check [M3]"]
 NL["NotificationListener [M4]"]
 GA["Google AuthorizationClient [M2]"]
 LOC["Fused location + clock [M2]"]
 DB[("Room + DataStore memory and settings [M2]")]
 KS[("Keystore device token [M1]")]
end
subgraph BE["VPS BACKEND - FastAPI + Docker + Caddy - TB2"]
 API["FastAPI + bearer auth + slowapi [M1]"]
 AG["LangGraph agent + tool permission guard [M1]"]
 MCPU["Utility MCP: time, weather [M2]"]
 MCPP["Device MCP proxy [M2]"]
 AUD[("Audit log + mcp_servers.yaml")]
 LF["Langfuse + Sentry"]
end
subgraph EX["THIRD PARTY - TB3"]
 STT["Groq Whisper STT"]:::ext
 LLM["OpenAI mini: router, answer, vision"]:::ext
 TTS["OpenAI TTS stream"]:::ext
 WX["Open-Meteo"]:::ext
 GM["Gmail API readonly"]:::ext
 GC["Calendar API readonly"]:::ext
end
UI -->|"HTTPS REST + SSE, bearer, audio up, text/audio stream down"| API
PH <-->|"wss WebSocket: tool calls and minimised results"| MCPP
API -->|"audio"| STT
AG -->|"HTTPS minimised text or 1 JPEG"| LLM
API -->|"text to audio stream"| TTS
AG --> MCPU
AG --> MCPP
MCPU -->|"HTTPS lat/lon or city"| WX
GA -->|"HTTPS OAuth token from phone"| GM
GA -->|"HTTPS OAuth token from phone"| GC
API --> AUD
AG --> LF
ROBOT["Later: robot replaces the phone as the device, same tool list via Device MCP"]:::oos -.-> MCPP
```

## Diagram 2: Setup and onboarding

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
classDef oos fill:#eee,stroke:#999,stroke-dasharray:5 3,color:#888
S(["Start: install APK from Firebase App Distribution [M1]"]):::start --> P["Ask permissions: mic, camera, location, notifications [M1]"]
P --> PD{"Mic granted?"}
PD -->|No| PG["Show guide: why mic is needed, open Settings"]
PG --> PD2{"Granted now?"}
PD2 -->|No| STOP(["End: app cannot listen"]):::start
PD2 -->|Yes| BO
PD -->|Yes| BO["Ask battery-optimisation exemption so service stays alive [M1]"]
BO --> LD{"Location granted?"}
LD -->|No| CITY["Ask user to type a city, save in DataStore [M2]"]
LD -->|Yes| G
CITY --> G["Connect Google: scopes calendar.readonly [M2], gmail.readonly [M3]"]:::ext
G --> GD{"Signed in?"}
GD -->|No| GS["Calendar and Gmail helpers disabled, retry from Settings"]
GD -->|Yes| W
GS --> W["Enable WhatsApp notification access [M4]"]
W --> WD{"Access granted?"}
WD -->|No| WS["WhatsApp helper disabled, guide shown"]
WD -->|Yes| PAIR
WS --> PAIR["POST /pair with one-time code, returns device token [M1]"]
PAIR --> PR{"Pairing ok?"}
PR -->|"No, retry max 3 with backoff"| PAIR
PR -->|"No after 3"| FAIL(["End: show pairing error"]):::start
PR -->|Yes| KS[("Save token in Keystore")]
KS --> M{"Choose Memory ON or OFF"}
M -->|ON| MO["DataStore: memory ON"]
M -->|OFF| MF["DataStore: memory OFF, no long-term writes"]
MO --> ST["Place on stand"]
MF --> ST
ST --> RD(["Ready: foreground service listening"]):::start
```

## Diagram 3: Core request lifecycle

Streaming vs blocking: utterance upload and STT are blocking; LLM answer, TTS and playback are streamed. Latency budget (targets to validate): wake beep 0.3 s on device; end-of-speech 0.5 s; upload + Groq STT 1 s; LLM first token 1.5 s including router call; first TTS audio 1 s. About 4 s total, inside the 3-6 s target (M1-T2). Tool and vision calls excluded.

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
classDef oos fill:#eee,stroke:#999,stroke-dasharray:5 3,color:#888
I(["Idle: foreground service listening [M1]"]):::start
I -->|"wake word Hey Robot, Porcupine on device"| A
I -->|"tap talk button, push-to-talk"| A
I -.->|"power press or lock screen"| AO["Add-on triggers, not in price"]:::oos
A["Beep + listening state, SoundPool [M1] ack under 1 s"] --> N{"Online?"}
N -->|No| OF["Android TTS: No internet [M1]"] --> I
N -->|Yes| C["Capture mic, Silero VAD finds end of speech [M1]"]
C --> ST["POST /stt audio over HTTPS to Groq Whisper [M1]"]:::ext
ST --> TD{"Text found?"}
TD -->|No| R{"Missed 2 times?"}
R -->|No| DC["Say: Didn't catch that"] --> C
R -->|Yes| I
TD -->|Yes| LM["Load memory: short-term always, long-term if ON, drop older than 5 min [M2]"]
LM --> MIN["Minimise: short request summary + needed context only [M1]"]
MIN --> AU{"Bearer token valid and under rate limit?"}
AU -->|"No: 401 or 429"| ER["Say: please re-pair / slow down"] --> I
AU -->|Yes| U["Agent understands question, picks helper, LangGraph [M1]"]
U --> H{"Which helper?"}
H -->|"none: chat or Q&A"| COL
H -->|"send WhatsApp, call, buy"| NV["Say: Not in this version"]:::oos --> TT
H -->|"camera, email, calendar, WhatsApp, weather, memory"| PG{"Permission allowed? allowlist + read-only + user grant"}
PG -->|No| GD["Turn-on guide or answer without tool"] --> COL
PG -->|Yes| T["Run tool: sub-flows 4a to 4f + audit log entry"] --> COL
COL["Collect results"] --> AN["LLM final answer, SSE stream, warm tone [M1]"]
AN --> TT["Sentence chunks to OpenAI TTS stream [M1]"]:::ext
TT --> PL["Play audio on phone [M1]"]
PL --> BI{"User speaks during playback? Silero VAD"}
BI -->|Yes| SP["Stop audio, cancel SSE + TTS jobs [M1-T3]"] --> C
BI -->|No| UM["Update memory: short-term save, long-term if ON [M2]"]
UM --> FW["Follow-up window: few seconds"]
FW --> FD{"User speaks again?"}
FD -->|Yes| C
FD -->|No| I
```

## Diagram 3b: Core request lifecycle (simplified, 4 stages)

In one line: wake, listen, speech to text, agent decides, tool if needed, answer, speak, listen again. Notes: upload and speech-to-text are blocking; LLM answer, TTS and playback are streamed. Time budget about 4 s to the first spoken word, inside the 3-6 s target.

```mermaid
flowchart LR
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
classDef oos fill:#eee,stroke:#999,stroke-dasharray:5 3,color:#888
subgraph L["1 LISTEN - phone"]
 I(["Idle: always listening"]):::start
 A["Beep, ack under 1 s [M1]"]
 N{"Online?"}
 C["Record until speech ends, Silero VAD [M1]"]
 ST["Speech to text, Groq [M1]"]:::ext
 TD{"Text found?"}
end
subgraph U["2 UNDERSTAND - backend"]
 MIN["Load memory + trim request to short summary [M1, M2]"]
 AU{"Token valid and under rate limit?"}
 AG["Agent picks helper, LangGraph [M1]"]
end
subgraph X["3 ACT - tool"]
 H{"Which helper?"}
 PG{"Permission allowed?"}
 T["Run tool, see sub-flows 4a to 4f, audit log [M2-M4]"]
 NV["Say: Not in this version"]:::oos
 GD["Turn-on guide, answer without tool"]
end
subgraph S["4 SPEAK - phone"]
 AN["Answer streamed to text-to-speech [M1]"]:::ext
 PL["Play audio"]
 BI{"User interrupts?"}
 UM["Update memory, 5 min short-term [M2]"]
 FD{"User speaks again in few seconds?"}
end
I -->|"wake word or talk button"| A --> N
N -->|No| OF["Say: No internet"] --> I
N -->|Yes| C --> ST --> TD
TD -->|"No, after 2 misses"| I
TD -->|"No, first miss: Didn't catch that"| C
TD -->|Yes| MIN --> AU
AU -->|"No: say re-pair or slow down"| I
AU -->|Yes| AG --> H
H -->|"chat or Q&A, no tool"| AN
H -->|"send, call, buy"| NV --> AN
H -->|"camera, email, calendar, WhatsApp, weather, memory"| PG
PG -->|No| GD --> AN
PG -->|Yes| T --> AN
AN --> PL --> BI
BI -->|"Yes: stop audio, cancel"| C
BI -->|No| UM --> FD
FD -->|Yes| C
FD -->|No| I
```

## Diagram 4a: Camera \[M3\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
T(["Tool: camera [M3]"]):::start --> PD{"Camera permission and phone unlocked?"}
PD -->|No| G["Say: turn on camera access or unlock phone"] --> E(["Return to main loop"]):::start
PD -->|Yes| O["Open CameraX, back lens, front if asked"]
O --> P["Take one photo"]
P --> BL{"Laplacian variance above threshold?"}
BL -->|No| HS["Say: Hold still, wait 2 sec"]
HS --> BC{"Blurry 3 times?"}
BC -->|No| P
BC -->|Yes| CS["Say: I can't see clearly + tip about light and steadiness [M3-T2]"] --> E
BL -->|Yes| RS["Resize to 1024 px, compress JPEG"]
RS --> V["Vision call: question + image over HTTPS to OpenAI mini vision"]:::ext
V --> VD{"Result?"}
VD -->|"API error or timeout"| VE["Retry once, then Say: can't look right now"] --> DEL
VD -->|"Low confidence"| UN["Say it is unsure, never guess [M3-T1]"] --> DEL
VD -->|Confident| NA["Name, describe or answer"] --> DEL
DEL["Delete photo from cache"] --> E
```

## Diagram 4b: Gmail \[M3\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
T(["Tool: gmail [M3]"]):::start --> TK{"Google token valid?"}
TK -->|No| RF["Silent refresh, AuthorizationClient"]:::ext
RF --> RD{"Refresh ok?"}
RD -->|"No: revoked or disconnected"| RV["Say: Gmail not connected, tools disabled [M3-T4]"] --> E(["Return to main loop"]):::start
RD -->|Yes| AC
TK -->|Yes| AC{"Which action?"}
AC -->|"unread or search"| L["messages.list is:unread, readonly, metadata only"]:::ext
AC -->|"read one"| RO["messages.get one id, truncate body"]:::ext
L --> LD{"Result?"}
RO --> LD
LD -->|"API error 429 or 5xx"| BO["Backoff retry x2, then Say: can't reach Gmail"] --> E
LD -->|None| NO["Say: no new emails"] --> E
LD -->|Data| MN["Minimise: count, top 5 senders + subjects; body only for read one [M3-T3]"]
MN --> SM["LLM summary"]
SM --> SV["Save email list to short-term for 'read the second one'"]
SV --> E
```

## Diagram 4c: Calendar \[M2\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
T(["Tool: calendar [M2]"]):::start --> TK{"Google token valid?"}
TK -->|No| RF["Silent refresh"]:::ext
RF --> RD{"Refresh ok?"}
RD -->|No| RV["Say: Google not connected, reconnect in app"] --> E(["Return to main loop"]):::start
RD -->|Yes| AC
TK -->|Yes| AC{"Which action?"}
AC -->|"today, tomorrow"| EV["events.list with timeMin/timeMax in device timezone, readonly"]:::ext
AC -->|"next event"| EN["events.list from now, max 1"]:::ext
EV --> LD{"Result?"}
EN --> LD
LD -->|"API error"| BO["Retry x2, then Say: can't reach calendar"] --> E
LD -->|None| NO["Say: nothing scheduled"] --> E
LD -->|Data| SM["LLM summary: titles + times [M2-T4]"]
SM --> SV["Save calendar list to short-term"] --> E
```

## Diagram 4d: WhatsApp \[M1 spike, M4 build\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef oos fill:#eee,stroke:#999,stroke-dasharray:5 3,color:#888
T(["Tool: whatsapp [M4]"]):::start --> NA{"Notification access granted?"}
NA -->|No| G["Say: turn on notification access"] --> E(["Return to main loop"]):::start
NA -->|Yes| Q["Query Room for unread alerts, on phone only"]
Q --> F{"Any found?"}
F -->|No| NO["Say: no new messages, and state scope: only alerts seen since access was on"] --> E
F -->|Yes| MN["Minimise: sender, chat, text, time [M4-T1]"]
MN --> SM["LLM summary with scope note: muted or dismissed may be missed"]
SM --> SV["Save list to short-term"]
SV --> MR["Mark as read in robot list only, WhatsApp untouched"] --> E
SD["Send or reply to WhatsApp"]:::oos -.-> NV["Say: Not in this version"]:::oos
```

## Diagram 4e: Weather and time \[M2\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
T(["Tool: time or weather [M2]"]):::start --> K{"Time or weather?"}
K -->|Time| TM["Device clock + timezone, no network"] --> E(["Return to main loop"]):::start
K -->|Weather| LS{"Location source?"}
LS -->|"coarse location granted"| LC["Fused location, coarse"]
LS -->|"denied"| CT{"City set in DataStore?"}
CT -->|No| AS["Say: which city?"] --> E
CT -->|Yes| LC
LC --> WX["Utility MCP calls Open-Meteo, today + forecast"]:::ext
WX --> WD{"Result?"}
WD -->|"API error"| WE["Retry x2, then Say: weather unavailable, not a guess"] --> E
WD -->|Data| WS["LLM sentence; save place + forecast to short-term for 'and tomorrow?' [M2-T2, T5]"] --> E
```

## Diagram 4f: Memory commands \[M2 session, M4 controls\]

```mermaid
flowchart TD
classDef start fill:#34c759,color:#fff
T(["Memory request [M4]"]):::start --> K{"Which command?"}
K -->|"save what you asked"| S1["Short-term only"] --> E(["Return to main loop"]):::start
K -->|"remember my style"| M{"Memory ON?"}
M -->|No| NO["Say: memory is off, turn on in Settings"] --> E
M -->|Yes| S2["Write preference to long-term Room"] --> E
K -->|"what do you know"| RD["Read stored items aloud"] --> E
K -->|"forget one thing"| F1["Delete that item, confirm aloud"] --> E
K -->|"forget everything"| CF{"Confirm?"}
CF -->|Yes| F2["Delete short-term + long-term [M4-T3]"] --> E
CF -->|No| E
```

## Diagram 5: Background jobs

```mermaid
flowchart TD
subgraph J1["Job 1: WhatsApp alert listener [M4]"]
 W1["Notification posted, NotificationListenerService"] --> W2{"From WhatsApp and a real message?"}
 W2 -->|"No: group summary, call, ongoing"| W3["Ignore"]
 W2 -->|Yes| W4{"Chat already viewed, notification cleared by user?"}
 W4 -->|Yes| W3
 W4 -->|No| W5["Save sender, chat, text, time to Room, phone only"]
end
subgraph J2["Job 2: Keep-alive [M1]"]
 K1["Foreground service heartbeat every 1 min"] --> K2{"Service + WebSocket alive?"}
 K2 -->|No| K3["Restart service, reconnect WebSocket with backoff 1,2,4 s up to 60 s"]
 K2 -->|Yes| K4["Mark phone online"]
end
subgraph J3["Job 3: Session memory timer [M2]"]
 M1["Every 1 min check last activity"] --> M2{"Idle over 5 min?"}
 M2 -->|Yes| M3["Wipe short-term memory"]
 M2 -->|No| M4["Keep"]
end
subgraph J4["Job 4: Retention purge, daily"]
 R1["Delete WhatsApp alerts, audit rows and traces older than N days"]
end
subgraph J5["Job 5: Uptime"]
 U1["UptimeRobot pings /health every 5 min"] --> U2{"Healthy?"}
 U2 -->|No| U3["Alert owner"]
 U2 -->|Yes| U4["OK"]
end
style J1 stroke:#e53935,stroke-dasharray:5 3
style J2 stroke:#e53935,stroke-dasharray:5 3
style J3 stroke:#e53935,stroke-dasharray:5 3
style J4 stroke:#e53935,stroke-dasharray:5 3
style J5 stroke:#e53935,stroke-dasharray:5 3
```

## Diagram 6: Error and resilience

Proposed limits: LLM/TTS timeout 15 s; retry twice at 0.5 s and 1.5 s plus jitter; circuit breaker opens after 5 failures in 60 s.

```mermaid
flowchart LR
classDef start fill:#34c759,color:#fff
X(["Error raised"]):::start --> K{"Type?"}
K -->|"No network"| A1["Android TTS: No internet; reconnect listener [M1]"]
K -->|"STT empty or failed"| A2["Retry once; 2 misses then idle [M1]"]
K -->|"LLM 429, 5xx or timeout"| A3["Retry x2 with backoff; breaker opens after 5 fails; Say: try again shortly"]
K -->|"TTS down"| A4["Fallback to Android TTS voice"]
K -->|"Tool API error"| A5["Retry x2; spoken failure; never guess"]
K -->|"Token expired or revoked"| A6["Silent refresh, else reconnect prompt"]
K -->|"Permission denied"| A7["Guide; answer without tool"]
K -->|"Phone WebSocket down"| A8["Backoff reconnect; tools say phone not reachable"]
K -->|"Crash or service killed"| A9["Crashlytics + Sentry report; auto-restart"]
A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 & A9 --> Z(["Spoken or visible message, back to idle, no dead end"]):::start
```

## Diagram 7: Data and privacy

```mermaid
flowchart LR
subgraph D["Stays on phone"]
 D1["Wake word + VAD audio processed on device, nothing sent before wake [M1]"]
 D2[("WhatsApp raw alerts, Room")]
 D3[("Memory + settings, Room and DataStore")]
 D4[("Tokens, Keystore")]
end
subgraph L["Leaves phone: HTTPS or wss only"]
 L1["Utterance audio to Groq STT"]
 L2["Short request summary + needed context to OpenAI"]
 L3["One resized photo to OpenAI vision, then deleted"]
 L4["Email sender, subject, snippet; WhatsApp sender + text, for summary only"]
 L5["Coarse location or city to Open-Meteo"]
end
subgraph C["User controls"]
 C1["Mute: stops wake word, releases mic + camera, nothing sent [M4-T2]"]
 C2["Mic and camera indicator in app + notification [M4]"]
 C3["View / clear memory, forget one or all [M4-T3]"]
 C4["Disconnect Google, revoke token [M3-T4]"]
end
subgraph B["Backend rules"]
 B1["Audit log: tool, time, allowed or denied, no content"]
 B2["Logs and Langfuse: latency + cost, content redacted"]
 B3["API keys only in server env, none in the APK"]
end
D2 -->|"only on user ask, minimised"| L4
D3 -->|"needed context only"| L2
```

## Diagram 8: Deployment and CI/CD

```mermaid
flowchart LR
classDef start fill:#34c759,color:#fff
classDef ext fill:#ff9f43,color:#000
DEV(["Push to GitHub"]):::start --> CI["GitHub Actions: lint + tests"]
CI --> T{"Tests pass?"}
T -->|No| FX["Fail build, notify"]
T -->|Yes| BB["Build backend Docker image"]
BB --> DP["Deploy to DigitalOcean VPS over SSH, docker compose"]
DP --> CD["Caddy reverse proxy, automatic HTTPS"]
CD --> HC{"/health ok?"}
HC -->|No| RB["Roll back to previous image"]
HC -->|Yes| LIVE["Live: FastAPI + Langfuse"] --> MON["UptimeRobot + Sentry"]
T -->|Yes| AB["Build signed APK, Gradle"] --> FAD["Firebase App Distribution"]:::ext
FAD --> IN["Install on client's Android phone"] --> CR["Crashlytics reports"]
SEC["Secrets in GitHub Secrets and VPS env, never in repo"]
```
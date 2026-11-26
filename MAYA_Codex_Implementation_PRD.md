# MAYA — Comprehensive Product Requirements & Codex Implementation PRD

**Document type:** Product Requirements Document + Technical Implementation Specification  
**Version:** 1.0  
**Date:** 26 November 2026  
**Product:** MAYA — Intelligent Calling, Real-time Protection  
**Primary platform:** Android  
**Implementation foundation:** Amadz Android dialer (Apache-2.0), adapted into MAYA  
**Related protection code:** RAKSHA / VoiceGuard repository  
**Audience:** Codex, Android engineers, backend engineers, QA, product owner

---

## 0. Executive instruction to Codex

Build MAYA as a **real, native Android calling application**, not as a visual prototype, not as a VoIP-only app, and not as a collection of screens backed by hard-coded sample data.

MAYA has two real calling transports:

1. **MAYA Phone — SIM calling.** The primary app experience. MAYA becomes the user's chosen Android default phone app and handles the ordinary cellular call interface through Android Telecom.
2. **MAYA Internet Calls — app-controlled VoIP.** A secondary calling mode inside MAYA. It uses a real signalling and WebRTC media pipeline. It must be integrated with Android Telecom where the platform supports the chosen design, while keeping the existing SIM-call path intact.

Both calling modes share the MAYA visual system and the MAYA LIVE protection interface, but they do **not** have identical analysis capabilities. For normal SIM calls, MAYA can use call metadata and supported caller-verification/reputation sources; it must not pretend it can analyse the remote cellular-call audio. For MAYA Internet Calls, MAYA owns the WebRTC media stream and can pass the actual remote audio frames to VoiceGuard, but a credible anti-spoof verdict remains disabled until a real, validated model is supplied and passes the model acceptance criteria in this document.

### Non-negotiable development rules

- Inspect the complete checked-out repository before changing code.
- Use Amadz as the cellular dialer foundation. Do not discard its working Android Telecom implementation to create a simpler fake dialer.
- Preserve and correctly attribute Apache-2.0 material from Amadz.
- Never copy the upstream release keystore, signing passwords, or signing identity.
- Do not claim a feature works because a Compose screen, button, animation, or fake repository exists.
- Do not invent a number reputation provider, carrier verification, server, account, push delivery, audio stream, transcription, AI model, risk score, or call result.
- Fakes are allowed only in unit tests, instrumentation tests, and a clearly separated internal demo/debug build. They must never be used by a release build.
- When a capability cannot be delivered because credentials, a server, a supported Android API, or a validated model are missing, implement a typed `UNAVAILABLE` / `NOT_CONFIGURED` state, explain the missing dependency in the UI or developer diagnostics, and document the exact next requirement.
- Never use AccessibilityService, hidden APIs, microphone tricks, call-recording workarounds, or other bypasses to capture cellular-call audio.
- A successful build is not proof that real calls work. Provide device-test evidence for SIM and VoIP calling separately.

---

## 1. Product vision and positioning

### 1.1 Product statement

**MAYA is a complete Android calling experience with a beautiful, live protection layer.** It combines an everyday phone dialer, contacts and call history, a real internet-calling option, and an explainable safety panel that tells the user what MAYA can actually verify about a call.

The defining experience is **MAYA LIVE**: an integrated, collapsible panel on the active-call screen. It gives the user a clear, calm view of caller information and available protection signals without taking over the entire call UI or making unsupported claims.

### 1.2 Product principles

1. **Calling first.** Answering, rejecting, ending, muting, routing, and managing calls must remain reliable even if every protection service is offline.
2. **Truth over theatre.** Visual energy is welcome; fabricated detection is not. A waveform must correspond to actual available media data or be clearly identified as a call-state animation.
3. **Evidence over mystery scores.** Show the evidence behind a warning. Do not collapse unrelated signals into a false-precision percentage.
4. **Privacy by default.** Do not store raw call audio. Do not upload contacts or call history without a clear, explicit user choice and an understandable purpose.
5. **One coherent product.** SIM and internet calls should feel like MAYA, but the UI must disclose which features are available in each mode.
6. **Human-crafted interface.** Avoid generic AI dashboards, card overload, arbitrary gradients, fake graphs, and noisy microcopy.
7. **Accessible motion.** Fluid animation should be polished and performant, with reduced-motion controls and static fallbacks.

### 1.3 Target platform and first release assumptions

- Android native application, written primarily in Kotlin.
- Jetpack Compose for new UI; retain stable upstream UI where required until the equivalent is implemented and tested.
- Use the Android Telecom framework for cellular call lifecycle and the system's supported calling integrations.
- Initial minimum Android version should remain compatible with the checked-out Amadz project unless a documented technical reason requires a change. Do not raise `minSdk` casually.
- Design for phones first, including multi-SIM devices, Bluetooth audio devices, different screen sizes, and current Android permission/notification rules.
- Do not claim tablet, Wear OS, Android Auto, or iOS support in this release unless specifically implemented and tested.

---

## 2. Confirmed product decisions

These decisions are confirmed and must not be re-opened as clarification questions during implementation.

| Decision | Confirmed direction |
|---|---|
| Visual style | **B — Wispr Flow-inspired:** fluid waveforms, expressive movement, translucent surfaces, elegant gradients, refined typography |
| Product scope | **All:** full dialer, calling, contacts, recents, MAYA LIVE, protection, settings, and internet calls |
| Calling support | **Both:** normal SIM calls and optional MAYA internet calls |
| Primary calling experience | SIM phone app remains the primary/default experience; VoIP is an additional mode, not a replacement |
| Protection UI | MAYA LIVE is integrated into the in-call screen by default and can be collapsed/expanded |
| Cellular voice analysis | Not available on ordinary third-party SIM calls on stock Android; show an honest limitation state |
| VoIP voice analysis | Technically possible from the real remote WebRTC stream; anti-spoof verdict requires a validated model |

### 2.1 Visual direction B — precise interpretation

Use the visual language of fluid, high-quality voice software as inspiration, **not a copy of Wispr Flow branding, assets, or exact screens**.

- Dark-first interface with a deep ink/graphite foundation.
- Expressive waveforms and soft motion used sparingly to communicate actual call or media state.
- Translucent surfaces and layered depth, while preserving text contrast and legibility.
- Elegant gradients that feel atmospheric rather than neon-heavy or arcade-like.
- Strong typography hierarchy, generous spacing, and deliberate alignment.
- Large, calm call controls with clear touch targets.
- Subtle haptics only for meaningful actions and only where supported.
- No random floating particles, excessive glowing borders, spinning rings around every card, or constant motion when nothing is happening.
- Provide a reduced-motion setting and respect Android animation scale/accessibility preferences.

**Important animation rule:** a live-looking waveform must not be animated from invented data. On a SIM call where MAYA does not have remote call audio, show a restrained call-state visual (for example, connected / ringing / held) and a clear `Voice analysis unavailable for SIM calls` state. Do not animate it as though the other caller's voice is being analysed.

---

## 3. Platform constraints and integration decisions

This section is a hard technical contract, not optional product wording.

### 3.1 Android default dialer

MAYA Phone must implement the public Android default phone-app contract:

- Handle `Intent.ACTION_DIAL` and the relevant `tel:` dial intents.
- Request `RoleManager.ROLE_DIALER` using the platform role flow. Do not silently change the user's default dialer.
- Implement a functioning `InCallService` with incoming and ongoing call UI.
- Handle calls supplied by Android Telecom without assuming that every call is a SIM call.
- Use `TelecomManager.placeCall(...)` in the supported default-dialer path. Preserve emergency-call handoff to the preloaded system dialer as required by Android.
- Do not return a null `InCallService` binding or disable the service dynamically while holding the dialer role.
- Preserve call state and controls when the app process/activity is recreated.

**Platform references:**
- Android — Build a default phone application: https://developer.android.com/develop/connectivity/telecom/dialer-app
- Android — Telecom framework overview: https://developer.android.com/develop/connectivity/telecom
- Android — `InCallService`: https://developer.android.com/reference/android/telecom/InCallService

### 3.2 Call-screening and caller verification

- `CallScreeningService` is a distinct Android capability. Do not assume that requesting the default-dialer role automatically grants every call-screening role or permission.
- If MAYA implements a screening service, follow the role and manifest requirements for the target Android version and respond within the platform's required time window. Android documentation specifies a five-second response window for incoming call screening.
- Screening must be fast and fail open by default unless the user explicitly configures a different policy. Remote reputation lookups must not delay ringing or the Telecom response.
- Use `Call.Details` fields and carrier verification status only when the platform supplies them. `PASSED` means the platform/network verification passed; it is not proof of the caller's identity or intent. `FAILED` is a warning signal, not proof of a scam. `NOT_VERIFIED` is unknown, not a failed verification.
- If the feature is unavailable on a device or role is not granted, display `Not enabled on this device` or `Not available`, not a fabricated status.

**Platform references:**
- Android — `CallScreeningService`: https://developer.android.com/reference/android/telecom/CallScreeningService
- Android — Telecom screening overview: https://developer.android.com/develop/connectivity/telecom

### 3.3 Cellular-call audio restriction

On ordinary Android devices, an ordinary third-party application does not obtain the cellular call's remote uplink/downlink audio simply by becoming the default dialer, implementing `InCallService`, or requesting `RECORD_AUDIO`.

Therefore, for ordinary SIM calls:

- Do not start a fake remote audio stream.
- Do not claim that MAYA is listening to the caller.
- Do not show a live AI-voice score, transcription, synthetic-voice verdict, conversation sentiment, or scam-intent verdict unless a legitimate, supported OEM/system integration has been implemented and independently verified.
- Set voice analysis to `NOT_AVAILABLE_CELLULAR_AUDIO_RESTRICTED`.
- Explain the limitation in the MAYA LIVE panel without frightening or confusing the user.
- Do not attempt AccessibilityService, hidden APIs, privileged permissions, loopback microphone tricks, speakerphone recording, or call-recording workarounds.

An OEM/system-signed partnership would be a separate future project with its own permissions, compliance, and test evidence. It is not part of this normal third-party Android implementation.

### 3.4 VoIP and Android Telecom

MAYA Internet Calls must use a real VoIP stack. The preferred architecture is:

1. WebRTC owns the actual local and remote media tracks.
2. A managed `ConnectionService` registers MAYA's VoIP account with Android Telecom, where supported.
3. MAYA's `InCallService` presents the unified call UI for both system cellular calls and MAYA-managed VoIP calls.
4. The remote WebRTC audio track is separately made available to the VoiceGuard processing adapter. Do not try to derive remote audio from Telecom call controls.
5. The app manages WebRTC signalling, connection state, audio focus/routing coordination, and cancellation. Android Telecom continues to own call lifecycle integration and system call surfaces.

Before implementing this, Codex must read the current Android Telecom documentation and the checked-out Amadz implementation. Create a short Architecture Decision Record (ADR) for managed `ConnectionService` integration, audio mode, hold support, concurrent-call behaviour, Bluetooth routing, and fallback behaviour. If an OEM or API constraint prevents the unified managed-connection approach, document the verified constraint and implement a clearly separate MAYA VoIP call screen while retaining the exact same MAYA design system. Do not silently convert the app into a VoIP-only calling experience.

**Platform references:**
- Android — `ConnectionService`: https://developer.android.com/reference/android/telecom/ConnectionService
- Android — Telecom framework overview and app integration models: https://developer.android.com/develop/connectivity/telecom

### 3.5 VoiceGuard model reality

The inspected RAKSHA/VoiceGuard repository contains a Python signal-feature / heuristic fallback and an optional ONNX adapter, but the ONNX model weights are not bundled in the repository. The heuristic fallback is not a trained modern voice-clone detector and can return `INCONCLUSIVE` for normal speech.

The checked-in adapter's expected input contract must be confirmed against the exact commit before any mobile integration. The inspected code expects a mono, 16 kHz float32 signal with 32,000 samples for its ONNX path and supports a scalar spoof probability or two-class logits. These details are not proof that a compatible, licensed, calibrated model file exists.

**Do not claim the following unless separately proven:**
- `maya-lr-v1` or any model whose file is not present and licensed.
- A specific false-positive rate, recall, accuracy, or benchmark from a project note that is not backed by reproducible evaluation assets.
- That a caller is a real person, a genuine human, or a known individual based on voice analysis.
- That a model's `bonafide` score proves the person is who they claim to be.

The supported UI language is probabilistic and limited, for example `Potential synthetic-voice indicators` or `No spoof indicators detected by the configured model`. Never say `100% human`, `definitely AI`, or `verified identity` based on an audio classifier.

---

## 4. Product scope and functional requirements

### 4.1 MAYA Phone — dialer and SIM calling

**P0 — required for the first usable release**

- Request and correctly manage the Android default-dialer role.
- Support `ACTION_DIAL` and `tel:` intents.
- Dial pad with numeric entry, delete, long-press clear, and contact lookup.
- Place outgoing SIM calls using the appropriate Telecom flow.
- Incoming-call screen with answer and decline.
- Ongoing-call screen with elapsed duration and real call state.
- End call, mute microphone, speaker/audio route, keypad DTMF, hold/resume where supported by the connection.
- Handle call state transitions: ringing, dialing, connecting, active, held, disconnecting, disconnected, and error.
- Handle multi-SIM account selection and use the platform's supported default subscription behaviour.
- Respect Bluetooth audio routing and wired/headset route changes.
- Support call waiting / concurrent-call state as available from Telecom; never display an action as enabled when the current call does not support it.
- Preserve emergency-call handoff to the system dialer.
- Graceful fallback to system dialer if MAYA is no longer the selected default app or is missing required capability.

**P1 — required for complete scope**

- Contacts list with permission-aware access, search, and contact detail.
- Favorites / speed-dial.
- Recent calls and missed calls.
- Call details: number/name, date/time, direction, duration, SIM/account where available, and supported protection notes.
- User-managed block list and unblock flow.
- Unknown caller handling.
- Settings for default dialer, caller identification, protection, notifications, privacy, appearance, haptics, and reduced motion.
- Export/delete local app-specific records where appropriate. Do not claim to control the Android system call log beyond platform permissions and APIs.

**P2 — only after P0/P1 are stable**

- Optional floating/minimized call companion only through supported Android surfaces (e.g. notifications or a platform-supported picture-in-picture experience). Do not require `SYSTEM_ALERT_WINDOW` by default.
- Additional themes and polished customization.
- Advanced call summaries only if a real, permitted data source and clear consent model exist.

### 4.2 MAYA LIVE — shared protection panel

MAYA LIVE lives directly inside the call screen. It is visible by default in a compact form and can be expanded to show signal details.

It is not a separate fake dashboard. It consumes state from the actual call session and protection domain.

**Panel sections:**

1. **Caller identity** — contact match, user-saved name, or number supplied by Telecom. Clearly label the source.
2. **Number reputation** — status from a real provider or local user reports, with provider, freshness, report count, and confidence/limitations when the provider supplies them.
3. **Carrier verification** — passed, failed, not verified, or unavailable, strictly from the platform-provided signal.
4. **Voice authenticity** — available only for eligible MAYA Internet Calls when the remote audio stream is actually accessible and a validated model is configured. Otherwise show the appropriate reason.
5. **Scam indicators** — only from real, defined evidence. For example, reputation flags or a separately validated conversation-analysis feature. Do not infer this from a synthetic-voice result.
6. **Why this status?** — a concise explanation of which signal caused a warning, its source, and what MAYA could not assess.

**Required status vocabulary:**

| Signal | Allowed states |
|---|---|
| Overall panel | `CHECKING`, `READY`, `LIMITED`, `UNAVAILABLE`, `ERROR` |
| Caller identity | `CONTACT_MATCH`, `NUMBER_ONLY`, `UNKNOWN`, `UNAVAILABLE` |
| Number reputation | `CHECKING`, `NO_KNOWN_REPORTS`, `REPORTED`, `UNKNOWN`, `PROVIDER_UNAVAILABLE`, `NOT_CONFIGURED` |
| Carrier verification | `PASSED`, `FAILED`, `NOT_VERIFIED`, `UNAVAILABLE` |
| Voice analysis | `NOT_STARTED`, `ANALYSING`, `NO_SPOOF_INDICATORS`, `POTENTIAL_SPOOF_INDICATORS`, `INCONCLUSIVE`, `INSUFFICIENT_AUDIO`, `MODEL_NOT_CONFIGURED`, `MODEL_ERROR`, `NOT_AVAILABLE_CELLULAR_AUDIO_RESTRICTED`, `USER_DISABLED` |
| Scam indicators | `NO_SUPPORTED_INDICATORS`, `INDICATORS_FOUND`, `UNKNOWN`, `NOT_CONFIGURED`, `UNAVAILABLE` |

Never map `UNKNOWN` to `SAFE`, `NOT_VERIFIED` to `FAILED`, `INCONCLUSIVE` to `GENUINE`, or lack of model to a green result.

### 4.3 Number reputation and caller identification

Implement a provider abstraction rather than hard-coding a made-up database.

- `CallerIdentityProvider` resolves a number to a contact or a configured caller-name source.
- `NumberReputationProvider` queries a configured service and returns structured evidence.
- `LocalUserReportRepository` stores reports submitted by the user on that device; do not present one user's report as a verified global fact.
- `CarrierVerificationSource` maps Android Telecom's supported verification status into MAYA's typed state.
- All lookups are non-blocking and bounded by timeouts.
- Cache only data whose source terms permit caching; apply TTL and deletion rules.
- If no real provider is configured, show `Caller reputation source not configured` and do not manufacture a score or report count.
- Use privacy-preserving number normalization. Do not upload a phone number to an external service without a clear disclosure and suitable user permission/consent.
- Do not automatically block calls based on an uncalibrated third-party label. The user must be able to review and choose.

### 4.4 MAYA Internet Calls — secondary VoIP feature

**Functional scope:**

- Account/session authentication through a real configured identity provider or backend. No fake sign-in success.
- User profile with a MAYA user ID and display name. No public exposure of phone contacts by default.
- Search/invite a MAYA user using a supported identifier or explicit invitation link.
- Start outgoing one-to-one audio call.
- Receive incoming call while app is foreground/background through an actual supported push/signalling path.
- Ringing, connecting, active, reconnecting, ended, rejected, busy, unavailable, and failed states.
- End, mute, speaker/audio route, Bluetooth route, hold/resume where supported, and elapsed duration.
- WebRTC media encryption using the supported secure configuration; never downgrade silently.
- STUN/TURN configuration with real credentials. TURN is required for reliable connectivity across restrictive NATs and networks; STUN-only success on one Wi-Fi network is not proof of production readiness.
- Call notifications and Android Telecom integration consistent with current platform rules.
- Clear network status and retry behaviour. Never show `Connected` until the media/call state confirms it.
- Optional in-call analysis toggle and a clear disclosure before analysis begins.

**VoIP backend requirements:**

- A real authenticated signalling service.
- Secure WebSocket or equivalent signalling channel.
- Session creation, invitation, accept/reject, offer/answer exchange, ICE candidate exchange, hangup and timeout.
- Authorisation so only call participants can access their session.
- Abuse controls: authenticated call initiation, rate limiting, invitation expiry, block/report, and rejection of malformed signalling messages.
- STUN/TURN service configuration and short-lived TURN credentials where supported.
- Push-notification integration for incoming calls when background delivery is required. If provider credentials are absent, clearly mark background incoming-call delivery as not configured; do not simulate a push.
- Health endpoint and structured server logs with sensitive content redacted.

**Development and production separation:**

- Provide a local development backend and local test configuration that can be started from the documented instructions.
- Use explicit development test accounts only in debug builds.
- Do not hard-code production secrets or ship development tokens in release builds.
- Document the external provider credentials and deployment steps required for internet-wide calling.
- When the backend/TURN/push configuration is missing, show `Internet calling is not configured` instead of a fake dial result.

### 4.5 VoiceGuard / voice-authenticity analysis

Voice analysis is a separately gated subsystem.

**Pipeline:**

1. Obtain the actual remote WebRTC audio track. The local microphone track must never be mistaken for the remote speaker.
2. Convert frames to the model's required sample rate/channel/format using deterministic, tested preprocessing.
3. Apply a bounded frame buffer and windowing policy. Do not accumulate an unbounded call recording.
4. Run inference on-device by default, using a compatible, licensed model runtime if a model is supplied.
5. Return a typed result with model version, timestamp, confidence/calibration metadata, and an explanatory reason.
6. Cancel and zero/release transient buffers when the call ends, the user disables analysis, or app lifecycle policy requires it.

**Required interface boundary:**

```kotlin
interface VoiceAnalysisEngine {
    val availability: VoiceAnalysisAvailability
    fun start(session: VoiceAnalysisSession): Flow<VoiceAnalysisUpdate>
    suspend fun stop(sessionId: String)
}
```

This is an illustrative contract. Adapt names and types to the checked-out project, but keep the domain boundary and the typed availability states.

**Model acceptance gate:** a model cannot be enabled in a release build until all are supplied and reviewed:

- Actual model artifact file and source/provenance.
- Redistribution and commercial-use licence.
- Input/output tensor signature and preprocessing specification.
- Reproducible parity tests against the reference implementation.
- Dataset provenance and a documented evaluation protocol.
- False-positive rate, recall, precision, calibration, and confidence intervals for the intended call conditions, including narrowband/telephony-like audio where relevant.
- Threshold selection rationale and a documented inconclusive region.
- Resource benchmarks for supported devices.
- Failure handling for missing, corrupt, unsupported, or incompatible model files.

Without this gate, ship the VoiceGuard interface and honest UI states, but keep detection disabled as a product capability. Do not label the heuristic fallback as an AI detector.

### 4.6 Scam intent / conversation analysis

Treat this as separate from voice authenticity. A synthetic-sounding voice does not prove a scam; a natural-sounding voice does not prove safety.

- V1 may show supported caller reputation and carrier-number verification only.
- Conversation-level scam analysis is disabled until a real speech-to-text and scam-intent service/model is configured, validated, privacy-reviewed, and disclosed.
- Do not run cloud transcription invisibly.
- Do not store transcripts by default.
- If later enabled, make the source and limitations visible, provide an explicit opt-in, and support immediate stop/delete.
- Do not create a generic percentage called `Scam probability` without calibrated evidence.

---

## 5. Information architecture and UX flows

### 5.1 Main navigation

Use a simple, recognisable navigation structure. Suggested primary destinations:

- **Phone** — dial pad, quick search, favorites.
- **Recents** — missed, incoming, outgoing, call details.
- **Contacts** — device contacts and MAYA contacts, with clear separation.
- **MAYA Calls** — internet-call contacts/invitations and recent MAYA calls.
- **Settings** — protection, permissions, privacy, appearance, account, diagnostics.

Do not cram every feature into a single scrolling dashboard. Make the phone/dial experience immediately obvious.

### 5.2 Incoming SIM call flow

1. Android Telecom sends the call to MAYA's `InCallService`.
2. MAYA creates/updates a real call-session state.
3. The incoming-call UI appears with contact/number details and primary answer/decline actions.
4. Quick local identity/reputation signals may load asynchronously. Their loading must not delay ringing or the user's answer action.
5. MAYA LIVE shows the signals it actually has.
6. Voice analysis explicitly reads `Not available for SIM calls` unless a legitimate supported system integration exists.
7. User answers/declines; call state updates from Telecom callbacks, not from button animation alone.

### 5.3 Active SIM call flow

- Show contact/number, duration, SIM label where available, call route, and large essential controls.
- MAYA LIVE is compact by default and expandable.
- Number reputation and carrier verification detail should include source and state.
- Voice analysis remains unavailable for the technical reason above.
- If a protection lookup fails, the call controls remain responsive and the panel reports the failure.

### 5.4 Outgoing SIM call flow

- Dial pad and contacts select a number.
- User chooses SIM/account when platform settings require it.
- Android Telecom places the call.
- Show connecting/ringing/active only from actual Telecom state transitions.
- Caller reputation may be displayed as information about the dialled number, but must not suggest that the recipient's identity has been independently verified unless a provider confirms it.

### 5.5 MAYA Internet Call flow

1. User selects a MAYA contact or enters a valid MAYA ID.
2. Authentication and presence/availability are checked against the real backend.
3. User initiates call; server creates a call session and sends invitation to the recipient.
4. Recipient gets a real incoming-call notification/surface.
5. On accept, signalling exchanges WebRTC session information and ICE candidates.
6. WebRTC confirms media connectivity; only then show active/connected.
7. MAYA LIVE can start remote-stream analysis only after the user is informed and the actual remote audio track is flowing.
8. End/reject/timeout tears down signalling, WebRTC tracks, analysis buffers, Telecom connection, and call notification.

### 5.6 Onboarding

Onboarding should be short and permission-aware:

1. Explain what MAYA is and that the user remains in control of default-dialer selection.
2. Explain why MAYA requests the default phone role and what it can do.
3. Request the `ROLE_DIALER` through Android's system dialog.
4. Request contacts access only when the user chooses to use device contacts; offer a usable no-contacts path.
5. Request notification permission where required for call notifications/background incoming-call experience; explain the impact if declined.
6. Request microphone permission only when the user starts or enables MAYA Internet Calls / voice analysis, not merely to show the dialer.
7. Explain any external number lookup or cloud processing before use.
8. Provide a privacy/settings route at all times.

Do not request all permissions at first launch without explaining each one. Do not request SMS, location, accessibility, or overlay permissions unless a separately justified and documented feature truly needs them. They are not required for the core product described here.

---

## 6. Technical architecture

### 6.1 Overall architecture

Use a layered, modular architecture. Existing Amadz files may be retained in their current packages during the first stable integration phase; move or refactor only where the change is low-risk and covered by tests.

```text
MAYA Android
│
├── App shell / navigation / onboarding
│
├── Phone (Amadz-derived)
│   ├── ACTION_DIAL + RoleManager
│   ├── InCallService
│   ├── Telecom call controller/orchestrator
│   ├── Call state repository
│   ├── Contacts / Recents / dial pad
│   └── Audio routes / multi-SIM / notifications
│
├── MAYA LIVE / Protection domain
│   ├── Caller identity
│   ├── Number reputation
│   ├── Carrier verification
│   ├── Scam-signal policy
│   ├── Voice authenticity state
│   └── Explainable protection aggregation
│
├── MAYA Internet Calls
│   ├── Authentication / account
│   ├── Signalling client
│   ├── Telecom ConnectionService adapter
│   ├── WebRTC media session
│   ├── Audio track/frame adapter
│   └── Push/incoming-call adapter
│
├── VoiceGuard
│   ├── Public domain interface
│   ├── PCM preprocessing
│   ├── Model runtime adapter (optional/gated)
│   ├── Result calibration / policy
│   └── bounded in-memory buffering
│
├── Design system
│   ├── Typography / colour / spacing
│   ├── Motion / waveform primitives
│   ├── Call controls
│   └── MAYA LIVE components
│
└── Data / infrastructure
    ├── Room / DataStore
    ├── secure local secrets
    ├── API clients
    └── diagnostics / feature configuration

Backend (separately deployable)
├── Authentication integration
├── Call session + signalling
├── TURN credential issuance
├── Reputation provider adapter (when configured)
├── Push notification integration (when configured)
└── health / abuse controls / structured logs
```

### 6.2 Recommended Android module structure

Codex must compare this proposal with the actual Amadz Gradle structure before moving files. Preserve a working upstream layout if a module split would create unnecessary churn.

```text
maya/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/kaivorstudios/maya/
│       │   ├── MayaApplication.kt
│       │   ├── MainActivity.kt
│       │   ├── app/
│       │   │   ├── MayaApp.kt
│       │   │   ├── MayaNavHost.kt
│       │   │   └── AppStartupCoordinator.kt
│       │   ├── di/
│       │   └── platform/
│       │       ├── permissions/
│       │       ├── notifications/
│       │       └── securestorage/
│       └── res/
│
├── core/
│   ├── model/
│   ├── common/
│   ├── database/
│   ├── network/
│   ├── datastore/
│   ├── designsystem/
│   └── testing/
│
├── phone/
│   ├── domain/
│   ├── data/
│   └── telecom/
│       ├── MayaInCallService.kt
│       ├── MayaCallController.kt
│       ├── MayaPhoneAccountRegistrar.kt
│       ├── MayaRoleCoordinator.kt
│       ├── MayaCallScreeningService.kt   # only if role/requirement is supported
│       └── CallUiEffectsHandler.kt
│
├── feature/
│   ├── onboarding/
│   ├── dialer/
│   ├── contacts/
│   ├── recents/
│   ├── incomingcall/
│   ├── ongoingcall/
│   ├── mayalive/
│   ├── protection/
│   ├── internetcalls/
│   ├── settings/
│   └── diagnostics/
│
├── protection/
│   ├── domain/
│   ├── data/
│   ├── reputation/
│   └── policy/
│
├── voiceguard/
│   ├── api/
│   ├── audio/
│   ├── inference/
│   └── testing/
│
├── internetcalls/
│   ├── domain/
│   ├── data/
│   ├── signalling/
│   ├── webrtc/
│   ├── telecom/
│   └── push/
│
├── backend/                       # separate service directory/repository if required
│   ├── README.md
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── src/
│   │   ├── server.ts
│   │   ├── auth/
│   │   ├── calls/
│   │   ├── signalling/
│   │   ├── turn/
│   │   ├── reputation/
│   │   ├── push/
│   │   └── observability/
│   └── tests/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── ADR/
│   ├── PERMISSIONS_AND_PRIVACY.md
│   ├── VOICEGUARD_MODEL_CONTRACT.md
│   ├── BACKEND_DEPLOYMENT.md
│   ├── DEVICE_TEST_MATRIX.md
│   └── RELEASE_CHECKLIST.md
│
└── LICENSES/
    ├── AMADZ_APACHE_2.0.txt
    └── THIRD_PARTY_NOTICES.md
```

This is a target structure, not an instruction to move every upstream source file in the first commit. A staged migration is safer.

### 6.3 Existing Amadz files to inspect and preserve

The inspected Amadz repository includes these important files. Verify paths at the checked-out commit before editing:

| Existing file | Responsibility | MAYA integration rule |
|---|---|---|
| `app/src/main/AndroidManifest.xml` | Telecom service and dial intent declarations | Preserve required service/intent contracts; update package names carefully |
| `core/CallService.kt` | Android `InCallService` lifecycle | Retain and adapt; this is central to real SIM calling |
| `core/DefaultCallOrchestrator.kt` | Call lifecycle and call actions | Preserve working actions; add MAYA event/state integration without bypassing Telecom |
| `core/CallUiEffectsHandler.kt` | Launches UI and notifications | Rebrand and integrate MAYA notification effects; avoid duplicate call UI launches |
| `domain/CallServiceAudioDelegate.kt` | Mute and speaker routing | Do not misinterpret as remote PCM access; preserve route controls |
| `ui/ongoingCall/CallActivity.kt` | Active-call activity | Retain as the call UI host until migration is tested |
| `ui/ongoingCall/CallScreen.kt` | Compose call screen | Add MAYA LIVE here or in a well-defined child composable |
| `ui/ongoingCall/CallViewModel.kt` | UI state/actions | Expose real call-session and MAYA LIVE state, not demo data |
| `domain/entity/CallState.kt` | Call state model | Extend compatibly; avoid breaking existing Telecom state transitions |
| `util/PermissionChecker.kt` | Role/permission requests | Review, rebrand, and update for current APIs without over-requesting |
| `app/build.gradle.kts` | App config | Inspect SDK, minSdk, signing, build types, dependencies |
| `gradle/libs.versions.toml` | Dependency versions | Keep one source of truth; verify compatibility before upgrading |

`CallServiceAudioDelegate` exposes mute/speaker controls; it is not a cellular audio capture API.

### 6.4 Core domain models

Create typed models rather than passing loosely structured strings through UI code.

Illustrative models:

```kotlin
enum class CallTransport { CELLULAR, MAYA_VOIP, OTHER_TELECOM }

data class MayaCallSession(
    val id: String,
    val transport: CallTransport,
    val direction: CallDirection,
    val lifecycle: CallLifecycle,
    val address: String?,
    val displayName: String?,
    val startedAtEpochMs: Long?,
    val phoneAccountLabel: String?,
)

data class MayaLiveState(
    val identity: CallerIdentityState,
    val reputation: NumberReputationState,
    val carrierVerification: CarrierVerificationState,
    val voiceAnalysis: VoiceAnalysisState,
    val scamIndicators: ScamIndicatorState,
    val explanation: List<ProtectionEvidence>,
)
```

Follow the existing project conventions and use sealed interfaces/data classes where they improve exhaustiveness. Do not make the final implementation depend on these exact illustrative names.

Every result that comes from a remote provider must include enough provenance for the UI to show its source and freshness. If the source does not provide a field, do not invent one.

### 6.5 Data and state flow

```text
Android Telecom
    -> MayaInCallService
    -> existing call orchestrator/controller
    -> CallSessionRepository / StateFlow
    -> CallViewModel
    -> CallScreen + MayaLivePanel

Call metadata + supported platform verification
    -> Protection use cases
    -> Identity / Reputation / Verification providers
    -> typed evidence results
    -> MayaLiveState
    -> MayaLivePanel

WebRTC remote audio track
    -> RemoteAudioTrackAdapter
    -> bounded PCM frame stream
    -> VoiceAnalysisEngine
    -> typed VoiceAnalysisUpdate
    -> MayaLiveState
    -> MAYA LIVE voice section

Call ended / user disables analysis
    -> cancellation coordinator
    -> WebRTC track detach
    -> VoiceAnalysisEngine.stop(sessionId)
    -> buffer release / transient data clearing
```

The call UI must not directly call HTTP APIs, WebRTC signalling functions, or model inference. Use ViewModels/use cases/repositories and dependency injection consistent with the existing app.

### 6.6 Persistence

- Use Room for structured local app-owned records where necessary (MAYA contacts/account cache, user-managed reputation notes, internet-call history, local block list).
- Use DataStore for small preferences and user settings.
- Do not duplicate Android's system call log into a second permanent data store unless there is a clear feature requirement and policy-compliant permission basis.
- Never persist raw call audio by default.
- Never persist live PCM frames or temporary model buffers.
- Store account tokens and secrets in secure platform-backed storage; do not place raw tokens in DataStore preferences or source code.
- Keep user consent state explicit and revocable.
- Provide deletion for MAYA-owned profile/account data using the real backend API. Do not claim remote deletion if only local cache was cleared.

### 6.7 Backend architecture

A separately deployable backend is required for reliable internet-wide VoIP. Keep the server independent of the Android UI.

Recommended service boundaries:

- **Auth adapter:** validates real user identity tokens. Provider selection/configuration must be documented; no fake production authentication.
- **Call session service:** creates and authorises call sessions, tracks ringing/accepted/rejected/ended/expired states.
- **Signalling gateway:** authenticated WebSocket endpoint for SDP offer/answer and ICE candidate exchange. Validate message shape and session membership.
- **TURN credential endpoint:** issues short-lived credentials from a configured TURN service. Never expose a static long-lived TURN secret to the Android app.
- **Push adapter:** sends real incoming-call notifications through a configured push provider. Unconfigured push must be clearly reported.
- **Reputation adapter:** optional provider interface. It must return `NOT_CONFIGURED` until a real vendor/API is selected and configured.
- **Health/diagnostics:** readiness/liveness endpoints, dependency status, latency, redacted structured logs.

The backend may use a straightforward typed stack such as TypeScript + Node.js + Fastify/WebSocket, PostgreSQL for durable account/call metadata, and a separately configured TURN server. Codex must document the exact selected versions and deployment topology. Do not over-engineer microservices for the initial product.

**Backend data minimisation:** store only account, call-routing, abuse-prevention, and necessary operational metadata. Do not store audio, transcripts, or phone contact books as a default behaviour. Define retention and deletion policies in `docs/PERMISSIONS_AND_PRIVACY.md`.

### 6.8 Feature configuration and release gating

Create a central capability/configuration model. Example capabilities:

- `cellularDialerEnabled`
- `callerReputationConfigured`
- `carrierVerificationSupported`
- `callScreeningRoleGranted`
- `mayaVoipBackendConfigured`
- `turnConfigured`
- `incomingPushConfigured`
- `voiceModelInstalledAndValidated`
- `conversationAnalysisConfigured`

The app derives actual UI availability from runtime capability checks and configuration. Never set a flag to `true` simply to make the UI look complete.

Release builds must not contain debug fake providers, static simulated call data, fake authentication, or seeded sample risk scores.

---

## 7. Visual system and interaction design requirements

### 7.1 Design system

Build reusable design tokens rather than styling individual screens ad hoc.

Define:

- Colour roles: background, elevated surface, translucent overlay, primary text, secondary text, accent, warning, critical, success, unavailable, outline.
- Typography roles: display, screen title, section title, body, secondary body, label, compact metadata, numeric timer.
- Spacing scale and consistent content margins.
- Shape/radius system for cards, call controls, pills, sheets, and waveform containers.
- Elevation/blur treatment with safe fallbacks for lower-performance devices.
- Motion tokens: duration, easing, spring stiffness/damping, reduced-motion substitute.

The palette should be dark-first and atmospheric. The exact values should be placed in one token file and reviewed in screenshots; do not spread colour literals across composables. Maintain accessible contrast in every state.

### 7.2 Motion language

- Use Compose animation primitives for transitions and a custom Canvas/Path waveform where needed.
- Animate only meaningful state changes: incoming call arrival, connection established, expanded MAYA LIVE, analysis status change, call ending.
- Waveform amplitude must come from the actual remote media stream when the app displays it as audio activity. If no remote frames are available, use a static/non-audio call-state treatment.
- A model processing animation must only run while the analysis engine reports `ANALYSING`.
- A warning transition may use a brief visual emphasis, but it must not look like a guaranteed threat alert when evidence is uncertain.
- Support reduced motion: replace liquid morphing/springs with opacity and simple state changes.
- Do not animate for animation's sake; avoid infinite loops when the UI is idle.

### 7.3 Accessibility and usability

- Every call action must have a readable label and content description.
- Tap targets should meet Android accessibility guidance.
- Do not rely on colour alone for risk state; use icon/text/description.
- Ensure contrast for translucent cards over gradients.
- Support font scaling and display size settings.
- Make call controls usable one-handed on common phone sizes.
- Ensure expandable MAYA LIVE does not push essential controls off-screen on small devices.
- Handle TalkBack focus order and dynamic state announcements without announcing every waveform frame.
- Include a reduced-motion option and respect system-level animation preferences.

### 7.4 Required visual states

Provide designed and tested states for:

- First run / permissions not granted.
- Not default dialer.
- No contacts permission.
- No number reputation provider.
- Network offline.
- Incoming, outgoing, connecting, active, held, reconnecting, ended, failed.
- Number unknown.
- Number with reports.
- Carrier verification passed, failed, or unavailable.
- SIM voice analysis unavailable.
- VoIP voice analysis model missing.
- VoIP analysis active.
- Analysis inconclusive / insufficient audio / model error.
- Internet calling backend not configured.
- TURN not configured / ICE connection failed.
- Notification permission declined.
- Call screening role not granted.

---

## 8. Security, privacy, and reliability requirements

### 8.1 Permission minimisation

Create a permission matrix in `docs/PERMISSIONS_AND_PRIVACY.md`.

For every manifest permission, document:

- Which specific feature needs it.
- When it is requested.
- What works without it.
- Whether it is runtime, role-based, or signature/system-level.
- How data is used and whether it leaves the device.

Do not request permissions simply because an upstream sample did. Review the checked-out manifest and remove unjustified permissions carefully.

### 8.2 Audio privacy

- No raw cellular audio capture attempts.
- No raw VoIP audio storage by default.
- No hidden audio upload or transcription.
- Voice analysis starts only when the user has been informed and the configured capability is genuinely available.
- Processing defaults to on-device where a valid model/runtime exists.
- If a later implementation uses cloud processing, it requires separate explicit consent, clear data-flow disclosure, transport security, retention policy, and a visible stop action.
- Stop analysis immediately when the call ends or the user disables it.
- Do not log PCM samples, transcripts, or full phone numbers in ordinary application logs.

### 8.3 Network and account security

- HTTPS/TLS for API calls and secure WebSocket for signalling.
- WebRTC secure media configuration; do not silently downgrade.
- Short-lived access/session credentials; refresh securely.
- Authorise every call-session operation server-side.
- Validate and rate-limit call invitations and signalling messages.
- Never ship service-role keys, TURN secrets, signing credentials, or private API keys in the APK or repository.
- Use Android Keystore-backed storage for sensitive client secrets where appropriate.
- Add basic abuse controls and block/report functionality for internet calls.

### 8.4 Data retention and logging

- Define the data inventory and retention period for every backend table and local entity.
- Keep server logs free of raw audio, transcripts, access tokens, and unnecessary phone-number PII.
- Provide a developer diagnostics screen that reports capability availability without exposing secrets.
- Use structured error codes; user-facing messages should be understandable and should not leak stack traces.
- Provide local-data clear and account-data deletion paths with honest completion states.

### 8.5 Call reliability

- Protection network errors must never block call answer/end/mute actions.
- UI state must be driven by Telecom/WebRTC state callbacks, not optimistic animations alone.
- Handle Android process death/activity recreation and reconnect notifications correctly.
- Ensure cleanup is idempotent: multiple end/error callbacks must not leak tracks, listeners, services, or analysis sessions.
- Do not block the main thread with database, network, audio conversion, or inference work.
- Bound every queue and timeout; define backpressure behaviour for audio frames.

---

## 9. Implementation stages and deliverables

Codex must work through these stages in order. Do not start with the finished visual UI before validating the telephony foundation.

### Stage 0 — Repository audit and build baseline

**Tasks**
- Inspect the entire local project, Git status, branches, Gradle modules, manifest, package IDs, min/target SDK, dependency versions, signing config, assets, tests, and build scripts.
- Identify whether the opened Codex workspace is the Amadz checkout or another project.
- If Amadz is not present, clone/fork it into the working repo or create a clearly documented clean integration branch. Do not blend unrelated old VoIP-only files without an explicit reason.
- Inspect the VoiceGuard repository separately and record the exact commit, model files, licences, tests, and missing artifacts.
- Create `docs/ARCHITECTURE.md`, `docs/DEVICE_TEST_MATRIX.md`, and an initial `docs/ADR/0001-calling-architecture.md`.
- Establish a clean baseline build and record existing failures before editing.

**Deliverables**
- Repository audit document.
- Baseline build/test result.
- File-level Amadz integration map.
- Dependency and permission inventory.
- VoiceGuard capability gap report.

**Exit gate**
- Codex can explain the real existing project and build it from a clean checkout, or explicitly document the blocker before product code changes begin.

### Stage 1 — MAYA-branded real SIM dialer

**Tasks**
- Rebrand app label, icons/placeholders, package/application ID, themes, and internal names.
- Preserve Amadz Apache-2.0 notices and add third-party notice documentation.
- Remove any use of upstream signing keystore or credentials; set up a new team-controlled signing configuration outside version control.
- Retain `InCallService`, `ACTION_DIAL`, Telecom call orchestration, incoming/ongoing UI, contacts, call logs, and multi-SIM flows.
- Implement role onboarding and safe role-loss fallback.
- Confirm emergency call handoff behaviour using system-supported flows; do not place emergency test calls casually.
- Replace only the UI required to establish MAYA visual identity. Keep telephony lifecycle logic stable.

**Deliverables**
- Installable debug APK.
- Default-dialer onboarding.
- Working dial pad and call screens.
- Device test checklist with evidence for incoming and outgoing SIM calls.

**Exit gate**
- Physical-device SIM incoming/outgoing calls work, and essential call actions work.
- No fake call state is used.
- Default-dialer role behaviour and fallback are verified.

### Stage 2 — MAYA LIVE cellular integration

**Tasks**
- Define typed protection domain models and repositories.
- Embed `MayaLivePanel` in the real active-call screen.
- Use actual caller/contact/call metadata from the active Telecom call.
- Implement carrier verification state using only platform-supplied information.
- Implement local user-managed number notes/reports.
- Add external reputation-provider interface and a truthful `NOT_CONFIGURED` state if no vendor credential is supplied.
- Set cellular voice analysis to `NOT_AVAILABLE_CELLULAR_AUDIO_RESTRICTED`.
- Make lookup timeouts/offline errors non-blocking.
- Add explanation/source/freshness details for each warning.

**Deliverables**
- MAYA LIVE panel on SIM calls.
- Typed signal contracts.
- Offline and unknown states.
- Tests showing no cellular remote-audio analysis is started.

**Exit gate**
- The panel is driven by actual call/session data.
- Call controls remain usable offline.
- No fake reputation/verification/voice result appears.

### Stage 3 — Full phone experience

**Tasks**
- Complete contacts, favorites, recents, call details, search, blocking, settings, privacy, and notification flows.
- Review multi-SIM, call waiting, Bluetooth, wired audio, speaker and hold/resume support.
- Add accessibility, font scaling, reduced motion, and small-screen layout work.
- Add permission-denial and role-revocation handling.

**Deliverables**
- Complete Phone/Recents/Contacts/Settings destinations.
- Permission and privacy documentation.
- Instrumentation tests for major navigation and state flows.

**Exit gate**
- All P0/P1 phone features are implemented and tested on at least one physical device; unsupported device variations are documented.

### Stage 4 — MAYA Internet Calls infrastructure

**Tasks**
- Implement backend project and local development environment.
- Implement real authentication/session validation. Debug identity is development-only.
- Implement call session lifecycle and secure signalling.
- Configure WebRTC, ICE, STUN/TURN, and audio device routing.
- Integrate MAYA VoIP with Android Telecom through managed `ConnectionService` if the ADR validates that route.
- Implement incoming call notification/push adapter. If provider credentials are missing, keep the corresponding capability disabled and document setup.
- Implement call cleanup, timeout, reconnect, busy, reject and failure states.
- Ensure cellular calls continue to work independently.

**Deliverables**
- Backend source, Docker/local run instructions, `.env.example` without secrets.
- One-to-one outgoing and incoming VoIP calls between two real app instances/devices in a configured environment.
- Call state and diagnostics screens.
- TURN and push setup documentation.

**Exit gate**
- Real audio flows in both directions between two distinct endpoints over more than one network condition.
- Call teardown and reconnect work.
- No mock signalling or fabricated `Connected` state is used.

### Stage 5 — VoiceGuard audio pipeline (not yet an AI verdict)

**Tasks**
- Implement `VoiceAnalysisEngine` interface and session lifecycle.
- Implement remote-only WebRTC track adapter.
- Add deterministic sample-rate/channel/format conversion, frame timestamps, bounded queues, cancellation, and buffer cleanup.
- Add an unavailable model provider that produces a typed `MODEL_NOT_CONFIGURED` state.
- Add automated tests for local-vs-remote track separation and lifecycle cancellation.
- If and only if a real model artifact is supplied, perform a model audit and build the runtime adapter.

**Deliverables**
- Working remote audio frame path in debug diagnostics with synthetic test tones/test fixtures only in tests.
- Model contract documentation.
- No production claim of AI voice detection when model is absent.

**Exit gate**
- Tests prove the remote track, not local microphone, reaches the adapter.
- Bounded memory and cancellation are verified.
- Release UI says `Model not configured` until model acceptance gates pass.

### Stage 6 — Validated voice-analysis model integration (conditional)

**Tasks**
- Verify model ownership/licence, artifact hash, tensor shape, preprocessing, outputs, calibration, dataset and evaluation.
- Reproduce reference outputs with mobile preprocessing/runtime.
- Test real-time performance on supported low/mid-range devices.
- Calibrate thresholds and inconclusive region.
- Add model version/provenance to results and diagnostics.
- Enable release feature flag only after acceptance review.

**Deliverables**
- Model card and evaluation report.
- Reproducible parity tests.
- Performance and memory report.
- Release-gated inference module.

**Exit gate**
- Every model acceptance requirement in section 4.5 is met. If any requirement is missing, stage remains incomplete and UI remains unavailable/inconclusive.

### Stage 7 — Hardening, security review, release preparation

**Tasks**
- Run unit, integration, instrumentation, backend contract, and device tests.
- Test offline, denied permissions, role revoked, process death, incoming call while backgrounded, WebRTC reconnect, model absent, model failure, provider timeout and server downtime.
- Review manifest permissions and exported components.
- Review network security and secret scanning.
- Verify licence/NOTICE files and remove upstream signing material.
- Run accessibility and reduced-motion checks.
- Prepare release build and signed artifact using team-owned credentials outside Git.

**Deliverables**
- Release candidate APK/AAB.
- Test report and known limitations.
- Permission/privacy documentation.
- Release checklist and signing instructions.

**Exit gate**
- No critical/high unresolved defect in calling, security, privacy, or data integrity.
- All enabled feature claims have corresponding implementation and test evidence.

---

## 10. Testing strategy

### 10.1 Unit tests

Required test groups:

**Telecom/call domain**
- Call lifecycle mapping from Telecom callbacks.
- Answer/reject/disconnect actions mapped to the correct call object.
- Multi-call selection and state transitions.
- Duplicate callbacks and idempotent cleanup.
- Role unavailable/revoked behaviour.

**MAYA LIVE / protection**
- Unknown number remains unknown.
- Provider not configured returns `NOT_CONFIGURED`.
- Provider timeout returns an unavailable/error state, not a clean result.
- Carrier `PASSED`, `FAILED`, `NOT_VERIFIED` map distinctly.
- Reputation evidence carries source and freshness.
- No generic risk score is produced without a configured, documented policy.
- Cellular transport always reports voice analysis as restricted/unavailable.

**VoiceGuard**
- Input frame validation.
- Resampling/channel conversion determinism.
- Bounded queue and backpressure behaviour.
- Cancellation at call end and user toggle-off.
- Local mic track is never passed to remote-caller analysis.
- Missing/corrupt/incompatible model returns typed unavailable/error.
- Model inference result mapping preserves inconclusive state and metadata.

**VoIP/signalling**
- Valid/invalid signalling payloads.
- Session membership and authorisation.
- Incoming/outgoing state transitions.
- Timeout, reject, busy, offline and reconnect handling.
- Expired/replayed invitation rejection.

### 10.2 Android instrumentation tests

- App launches and navigates.
- Dial pad input and contact search.
- Role onboarding UI and role-state handling where test environment supports it.
- MAYA LIVE rendering for all typed states.
- Permission grant/denial flows.
- Activity recreation during call UI.
- Reduced-motion and font scaling.
- Notifications for call state.
- Settings persistence.

Some Telecom role and true call behaviour may require a physical device or a carefully controlled emulator setup. Do not pretend a mocked call is a physical SIM test.

### 10.3 Physical-device SIM test matrix

At minimum, test on a physical Android phone with a working SIM:

| Scenario | Expected result |
|---|---|
| First launch, not default dialer | Clear onboarding and system role request |
| User declines default role | App remains usable for non-dialer features; no false claim that MAYA handles SIM calls |
| User grants default role | MAYA receives supported call UI callbacks |
| Incoming SIM call | Real incoming UI and ringing; answer/decline works |
| Outgoing SIM call | Real call placed through Telecom; state reflects platform |
| Active SIM call | Mute, speaker/route and end work |
| Call waiting / second call | Supported actions and state are accurate |
| Multi-SIM device | SIM/account selection follows Telecom behaviour |
| Bluetooth headset | Route changes are reflected and audio works |
| Offline during call | Call remains controllable; reputation panel shows offline/unavailable |
| Reputation service absent | `Not configured`, never a fake safety result |
| Voice analysis on SIM call | Explicitly unavailable; no remote audio collection attempted |
| Role revoked | Clear fallback and prompt to restore role if desired |

Do not place emergency calls as an ordinary acceptance test. Verify correct API handoff and document a safe, controlled validation strategy.

### 10.4 Two-device VoIP test matrix

Use two physical devices or one physical device and an appropriately configured second endpoint.

| Scenario | Expected result |
|---|---|
| Valid account sign-in | Backend validates identity; no local fake success |
| Outgoing VoIP call | Invitation reaches the real destination account |
| Incoming while foreground | Real ringing and accept/reject flow |
| Incoming while background | Delivered only if real push/Telecom configuration is working |
| Permission denied | Clear explanation; no fake connected call |
| Call accepted | Actual WebRTC media in both directions |
| Wi-Fi to mobile data | Reconnect or show honest network failure |
| TURN relay required | Call succeeds using configured TURN service |
| User hangs up | Both sides terminate and resources release |
| Remote party ends | Local UI ends from received state |
| Server unavailable | Call cannot connect; clear error state |
| Voice model absent | Audio may work; analysis says model not configured |
| Analysis disabled | No inference begins |

### 10.5 Performance and reliability tests

- No main-thread disk/network/inference work.
- No unbounded audio buffers.
- No duplicate ringing notifications.
- No leaked WebRTC tracks, Telecom callbacks, receivers, or foreground services after call end.
- UI remains responsive during protection lookups and model inference.
- Waveform/motion remains smooth on supported mid-range devices but degrades gracefully.
- Battery and CPU measurements for a 10-minute VoIP test call with analysis off and on.
- App process killed/recreated scenarios with correct system call handling.

### 10.6 Test data policy

- Sample numbers, caller names, risk labels, model outputs, and audio clips may exist in tests only.
- All fake repositories must be named explicitly (`Fake...`, `Test...`) and bound only in test/debug dependency graphs.
- Release dependency injection must bind real provider/configuration adapters.
- A release build must fail a CI check if demo seed data or test-only fake implementations are present in the production source set.

---

## 11. Acceptance criteria

The product is not considered complete merely because all screens compile. Acceptance is capability-based.

### 11.1 Core phone acceptance

- [ ] MAYA installs on a supported Android phone.
- [ ] User can request and grant the default phone role through the system flow.
- [ ] `ACTION_DIAL` is handled correctly.
- [ ] Real incoming SIM calls display in MAYA.
- [ ] Real outgoing SIM calls can be placed from MAYA.
- [ ] Answer, decline, hang up, mute, speaker/audio route, and supported hold/DTMF controls work.
- [ ] Multi-SIM behaviour is tested or device limitations are documented.
- [ ] Emergency call flow is not intercepted or broken.
- [ ] Call UI responds to actual Telecom state, not local fake state.
- [ ] Role loss and permission denial are handled honestly.

### 11.2 MAYA LIVE acceptance

- [ ] Panel is integrated into the real call screen.
- [ ] Panel is driven by the current call session.
- [ ] Unknown and unavailable are visually distinct from safe/verified.
- [ ] Each reputation/verification item has a real source or says not configured/unavailable.
- [ ] Carrier verification states are mapped correctly.
- [ ] Offline/timeout does not interfere with call controls.
- [ ] Cellular calls always show the explicit audio-analysis restriction state on stock Android.
- [ ] No false score, fake waveform, invented transcript, or fake verdict appears in production.

### 11.3 Internet calling acceptance

- [ ] Two real app instances/accounts can call each other through the configured backend.
- [ ] Signalling is authenticated and authorised.
- [ ] WebRTC media works bidirectionally.
- [ ] STUN/TURN behaviour is tested, including a relay-required network.
- [ ] Incoming call delivery works only when the real push configuration is present; otherwise capability is labelled unconfigured.
- [ ] Call end/reject/timeout/connection failure releases all resources.
- [ ] SIM calling still works independently and remains the primary phone experience.

### 11.4 VoiceGuard acceptance

- [ ] Remote WebRTC audio frames reach the analysis adapter only when allowed.
- [ ] Local microphone audio is not mistaken for remote caller audio.
- [ ] Audio buffers are bounded and transient.
- [ ] No raw call audio is stored by default.
- [ ] Missing model reports `MODEL_NOT_CONFIGURED`.
- [ ] Heuristic fallback is not marketed as a trained detector.
- [ ] No AI-voice claim appears until model acceptance gates pass.
- [ ] Results use careful probabilistic wording and never assert real-world identity.

### 11.5 UX, accessibility and privacy acceptance

- [ ] Visual style follows direction B while remaining readable and restrained.
- [ ] Essential call controls remain easy to access on small phones.
- [ ] Reduced motion works.
- [ ] Font scaling and TalkBack labels are tested.
- [ ] Permission requests are contextual and minimal.
- [ ] No secrets or signing keys are committed.
- [ ] Privacy and data-retention documentation is complete.
- [ ] User can disable analysis and delete MAYA-owned account/local data through actual implemented flows.

### 11.6 Release acceptance

- [ ] Clean checkout builds reproducibly.
- [ ] Unit/instrumentation/backend tests pass.
- [ ] Release build contains no debug fake providers or demo records.
- [ ] Licence and third-party notices are included.
- [ ] Team-owned signing credentials are used outside source control.
- [ ] Known limitations and unconfigured provider/model features are disclosed.

---

## 12. Strict no-fake-feature and no-false-claim policy

This policy overrides visual completeness, deadlines, and demo pressure.

### 12.1 Prohibited in production

- Hard-coded `97% safe`, `AI voice 92%`, caller risk scores, fake report counts, or fabricated provider names.
- Randomly changing waveform bars presented as the other caller's live audio.
- A fake call timer that runs before Telecom/WebRTC says the call is active.
- A fake `Connected` state before the remote WebRTC peer and media path are actually connected.
- Pretending a local microphone meter is remote caller audio.
- A fake `human verified`, `genuine human`, `AI detected`, or `scammer detected` status without a validated, correctly scoped source.
- Mock sign-in, sample users, fake push delivery, fake ringing, fake contact search, or fake call history in release builds.
- A warning generated solely to make the screen look active.
- Using `NO_KNOWN_REPORTS` to mean that a number is safe.
- Treating missing provider/model/network as a positive result.

### 12.2 Allowed fallback states

The following are valid product behaviours:

- `Number reputation source not configured`.
- `No known reports in [named source]` (only if that source actually returned this result).
- `Carrier verification not available`.
- `Voice analysis unavailable for SIM calls`.
- `Voice analysis model not configured`.
- `Insufficient audio for analysis`.
- `Analysis inconclusive`.
- `Internet calling server not configured`.
- `Incoming-call notifications not configured`.
- `Network unavailable — call could not connect`.

### 12.3 Required source-of-truth rule

Every displayed status must trace to one of:

1. Android Telecom callback/metadata.
2. Actual local contacts or user-saved data.
3. A configured, real external provider response.
4. A real backend response.
5. The actual remote WebRTC media pipeline.
6. A validated, configured model result.

If a value cannot trace to one of these sources, do not display it as factual UI.

### 12.4 Release build guard

Implement a release-build verification task or test that:

- rejects dependency bindings to test fake repositories;
- rejects demo seed data in release source sets;
- checks that all advertised production features have configuration/capability gates;
- checks that no `.jks`, `.keystore`, signing passwords, provider secrets, or test tokens are in tracked files;
- checks that the VoiceGuard release capability is disabled unless a validated model manifest and artifact are present.

---

## 13. Licensing, repository hygiene, and build configuration

### 13.1 Amadz licensing

The inspected Amadz repository declares Apache License 2.0. When reusing or modifying it:

- Preserve required copyright and licence notices.
- Include a copy of the Apache-2.0 licence.
- Mark modified files appropriately where required.
- Include third-party notices for dependencies and assets.
- Do not imply the original Amadz authors endorse MAYA.

Upstream repository: https://github.com/msusman1/Amadz

### 13.2 Signing and secrets

- Never reuse an upstream keystore or the upstream release signing identity.
- Generate a new team-owned signing key outside the repo and keep it backed up securely.
- Store signing credentials in local untracked properties or CI secret storage.
- Add `.env`, signing properties, keystore, API token, TURN secret, service-account key, and private config patterns to `.gitignore` as appropriate.
- Commit `.env.example` only with placeholder variable names and no real values.
- Run secret scanning before release.

### 13.3 Package naming

Use one team-owned package/application ID consistently. A proposed default is `com.kaivorstudios.maya`, subject to confirming ownership and existing Play Console/application identity. Keep it in one build configuration source; do not leave mixed `com.talsk.amadz` identifiers in production manifests or deep links unless a dependency requires them.

### 13.4 Build quality

- Keep dependency versions centralised in the version catalog where supported.
- Do not upgrade every dependency as a side quest.
- Use Gradle wrapper committed to the repo.
- Add CI for clean debug build, unit tests, lint/static checks, backend tests, and release guard.
- Document required Java/JDK, Android SDK, Gradle, Node (if backend uses TypeScript), and environment variables.

---

## 14. Required documentation Codex must maintain

| File | Required content |
|---|---|
| `README.md` | Product overview, capabilities, build/run, device requirements, current limitations |
| `docs/ARCHITECTURE.md` | Module map, domain boundaries, data flow, Android Telecom/VoIP integration |
| `docs/ADR/0001-calling-architecture.md` | Why/how the dialer and VoIP call integration are implemented |
| `docs/ADR/0002-voice-analysis.md` | Audio source, model gating, privacy, unavailable states |
| `docs/PERMISSIONS_AND_PRIVACY.md` | Permission rationale, data inventory, retention, deletion, network data flow |
| `docs/VOICEGUARD_MODEL_CONTRACT.md` | Model file, tensor contract, preprocessing, calibration, test evidence, or explicit not-configured status |
| `docs/BACKEND_DEPLOYMENT.md` | Backend setup, DB, signalling, TURN, push, secrets, deployment, health checks |
| `docs/DEVICE_TEST_MATRIX.md` | Device/OS, SIM tests, Bluetooth, multi-SIM, VoIP tests, results |
| `docs/RELEASE_CHECKLIST.md` | Build, licences, secrets, roles, privacy, enabled feature claims |
| `LICENSES/THIRD_PARTY_NOTICES.md` | All retained upstream libraries, assets, and licensing notes |

Update documentation when code changes the architecture. Do not leave docs describing features that do not exist.

---

## 15. Codex execution workflow

Codex should operate as an engineering agent, not a one-shot code generator that dumps hundreds of unverified files.

For every stage:

1. Inspect the relevant existing code and current Git diff.
2. State the files it intends to change and the reason.
3. Implement a coherent vertical slice.
4. Add/adjust tests alongside the feature.
5. Run the smallest relevant tests, then the full build/test set for that stage.
6. Inspect logs and fix actual failures; do not suppress tests or remove failing assertions to get green.
7. Summarise what is truly implemented, what was tested, what requires physical-device/provider configuration, and what is still unavailable.
8. Keep commits/changes small enough to review and revert.

If a stage cannot pass its exit gate, stop advancing dependent stages. Do not paper over a failure by generating screens for features whose data path does not exist.

### 15.1 First response expected from Codex

Before code edits, Codex should return:

- The checked-out repo path and branch.
- Whether Amadz is already the base or needs to be integrated.
- The current application ID, SDK levels, and build status.
- The exact list of Amadz source files it found.
- The exact VoiceGuard files/model artifacts found.
- Existing permissions and signing configuration risks.
- A proposed file-level implementation sequence.
- Any hard blocker requiring a user credential, backend endpoint, provider account, or model artifact.

It must not ask the user to re-explain the confirmed product direction.

---

## 16. Complete master prompt to paste into Codex

Paste this after opening the clean MAYA/Amadz Android workspace in Codex. Keep this PRD in the workspace as `docs/MAYA_Codex_Implementation_PRD.md` or at the repository root and instruct Codex to treat it as the governing specification.

> You are the lead Android, backend, WebRTC, and application-security engineer implementing MAYA. Read the complete `MAYA_Codex_Implementation_PRD.md` before coding. It is the authoritative product and technical specification. Do not ask me to reconfirm the product decisions in it.
>
> **Product decisions:** MAYA is a complete native Android calling app. The visual direction is B: fluid, expressive, translucent, elegant, Wispr Flow-inspired motion without copying its brand/assets. Scope is the full product: dialer, SIM calling, contacts, recents, MAYA LIVE, protection, settings, and internet calls. Calling support is both ordinary SIM calling and secondary MAYA Internet Calls. SIM calling remains the primary/default phone experience; VoIP is an additional capability.
>
> **Foundation:** Use the Apache-2.0 Amadz Android project as the cellular dialer foundation. Inspect its actual checked-out source and preserve working Android Telecom code, `InCallService`, `ACTION_DIAL`, call orchestration, contacts, recents, multi-SIM and call controls. Do not replace a working native dialer with a WebRTC-only app. Rebrand it as MAYA while preserving licence/attribution notices. Never reuse the upstream release keystore or signing credentials.
>
> **Hard Android limitation:** an ordinary third-party Android default dialer does not gain access to the remote cellular-call audio simply by using `InCallService` or requesting microphone permission. Do not attempt AccessibilityService, hidden APIs, privileged permissions, speakerphone tricks, or call-recording workarounds. On stock Android SIM calls, MAYA LIVE may use only the real call metadata and supported caller verification/reputation signals; voice analysis must say `NOT_AVAILABLE_CELLULAR_AUDIO_RESTRICTED`. No fake waveform, transcription, AI-voice score, or scammer verdict.
>
> **MAYA LIVE:** Build a real expandable panel inside the existing Compose active-call screen. It must be driven by the actual call session, Android Telecom metadata, real provider responses, and actual configured services. Keep caller identity, number reputation, carrier verification, voice authenticity, and scam-intent indicators as separate signals. Unknown is not safe; not verified is not failed; inconclusive is not genuine. Show source, freshness and limitations. Protection lookups must never block core call controls.
>
> **VoiceGuard:** The inspected RAKSHA VoiceGuard code has a heuristic fallback and an optional ONNX adapter, but the model weights are not bundled. The heuristic fallback is not a validated modern voice-clone detector. Build a clean Kotlin `VoiceAnalysisEngine` boundary and a remote-WebRTC-track-only PCM adapter. Do not label the local mic as the remote caller. Use bounded in-memory audio, deterministic preprocessing, cancellation and cleanup. Keep production detection disabled and report `MODEL_NOT_CONFIGURED` until a real licensed artifact, tensor contract, preprocessing parity, calibration and reproducible evaluation meet the model acceptance gates in the PRD. Never invent model metrics.
>
> **MAYA Internet Calls:** Implement a real authenticated signalling backend and WebRTC calling path as a secondary mode. Use secure signalling, authorised call sessions, STUN/TURN with short-lived credentials, real bidirectional audio, incoming-call delivery only when push is truly configured, and complete teardown. Evaluate managed `ConnectionService` integration with MAYA's `InCallService` and document the architecture decision. Do not show `Connected` until real signalling/media state supports it. If credentials or a TURN/push service are missing, implement an explicit unconfigured state and document exact setup; do not fake the capability.
>
> **No-fake-feature rules:** no hard-coded caller scores, fake reports, fake AI results, fake users, fake push, fake contacts, fake call history, fake live waveform, or mock sign-in in release builds. Fakes are allowed only in tests or a clearly separated debug/demo build. Every production value must come from Android Telecom, actual local data, a configured provider, the real backend, the actual remote WebRTC stream, or a validated model. If there is no real source, show `UNKNOWN`, `UNAVAILABLE`, `NOT_CONFIGURED`, or `INCONCLUSIVE`.
>
> **Execution:** Work through stages 0–7 in the PRD. First audit the repository and produce the required first-response report before editing. Then build and verify the rebranded SIM dialer before adding protection, then complete phone features, then VoIP infrastructure, then the VoiceGuard adapter, then optional validated model integration, then hardening. Do not skip exit gates. Make focused changes, run tests/builds after each stage, and test real SIM calling on a physical device. Do not claim a test passed if it was not run. Do not silence failing tests or remove assertions to make CI green.
>
> Keep the code native, maintainable, modular and consistent with the existing project. Prefer real working vertical slices over a huge disconnected implementation. Keep the user updated with exact changed files, commands run, test outcomes, physical-device checks still required, and any credentials/model/provider blockers. The final report must distinguish implemented, tested, untested, and unavailable features.

---

## 17. Source references and repository inputs

### Repositories

- Amadz Android calling foundation: https://github.com/msusman1/Amadz
- RAKSHA / VoiceGuard source: https://github.com/thechosenone1821-tech/bec-defence

### Official Android platform documentation

- Build a default phone application: https://developer.android.com/develop/connectivity/telecom/dialer-app
- Telecom framework overview: https://developer.android.com/develop/connectivity/telecom
- `InCallService`: https://developer.android.com/reference/android/telecom/InCallService
- `CallScreeningService`: https://developer.android.com/reference/android/telecom/CallScreeningService
- `ConnectionService`: https://developer.android.com/reference/android/telecom/ConnectionService

### Verified starting-point notes from the integration audit

- Amadz is a Kotlin/Jetpack Compose Android dialer using Android Telecom.
- Its active-call Compose screen is the intended location for the MAYA LIVE panel.
- Its current audio delegate exposes mute/speaker routing controls; this does not mean it can capture cellular remote audio.
- The inspected RAKSHA repository contains Python VoiceGuard code, but no complete Android dialer module and no bundled validated model weights in the inspected default branch.
- The final Codex workspace and exact commits must be re-inspected before implementation. Do not assume the local checkout is unchanged from this audit.

---

## Final product rule

**MAYA should look alive because its interface is beautifully designed—not because it invents activity.** Build the real phone app first, connect every status to a real source, and let the UI be honest about what it can and cannot analyse. A truthful `Unavailable` state is a valid product state. A fake detection result is a product defect.

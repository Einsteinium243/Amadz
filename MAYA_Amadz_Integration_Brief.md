# MAYA + Amadz Integration Brief

**Purpose:** Turn the existing VoiceGuard/MAYA concept into a native Android phone application by using Amadz as the cellular-dialer foundation and integrating MAYA protection into the call experience.

**Prepared:** 26 November 2026  
**Upstream calling foundation:** https://github.com/msusman1/Amadz  
**Known VoiceGuard repository:** https://github.com/thechosenone1821-tech/bec-defence  

---

## 1. Product direction

MAYA should be one Android application with two distinct calling modes:

1. **MAYA Phone (primary):** the user's own default Android phone app for ordinary SIM-based cellular calls. Use Amadz as the starting point for the dialer, contacts, call history, call lifecycle and in-call UI.
2. **MAYA Internet Calls (secondary):** optional in-app VoIP calling. This is where MAYA can access the WebRTC media tracks and run true real-time voice analysis on the remote audio stream.

The cellular dialer must not be replaced by a VoIP-only app. The VoIP feature must not become the main calling experience.

## 2. What was verified in Amadz

The upstream repository is a native Android/Kotlin project. Its README describes a full calling app with incoming, outgoing and ongoing call handling, foreground call service, full-screen incoming-call notifications, call history, contacts, multi-SIM support, call controls, call blocking and settings.

Relevant existing files:

- `app/src/main/AndroidManifest.xml` — declares `ACTION_DIAL` handling and an `InCallService` with `IN_CALL_SERVICE_UI=true`.
- `app/src/main/java/com/talsk/amadz/core/CallService.kt` — extends Android `InCallService`; receives `onCallAdded` / `onCallRemoved` and delegates them to the call orchestrator.
- `app/src/main/java/com/talsk/amadz/core/DefaultCallOrchestrator.kt` — tracks call state and handles answer, hang-up, hold, mute, speaker and DTMF actions.
- `app/src/main/java/com/talsk/amadz/core/CallUiEffectsHandler.kt` — launches the call activity and call notifications.
- `app/src/main/java/com/talsk/amadz/domain/CallServiceAudioDelegate.kt` — currently exposes only `setMicMuted` and `setSpeaker`.
- `app/src/main/java/com/talsk/amadz/ui/ongoingCall/CallActivity.kt` — hosts the active-call Compose screen.
- `app/src/main/java/com/talsk/amadz/ui/ongoingCall/CallScreen.kt` — the main Compose call UI; this is the natural place to embed the MAYA LIVE panel.
- `app/src/main/java/com/talsk/amadz/ui/ongoingCall/CallViewModel.kt` — exposes the call state and call actions to the UI.
- `app/src/main/java/com/talsk/amadz/domain/entity/CallState.kt` — sealed call-state model.
- `app/src/main/java/com/talsk/amadz/util/PermissionChecker.kt` — contains the default-dialer role request flow.
- `app/build.gradle.kts`, `gradle/libs.versions.toml` — application and dependency configuration.

Amadz uses Kotlin, Jetpack Compose, Android Telecom, Hilt, Navigation 3, Paging and DataStore. It targets a modern Android SDK and currently specifies `minSdk = 26` in the app Gradle file. Confirm the toolchain and dependency versions in the actual checkout before changing them.

## 3. Critical distinction: call controls are not call audio

Amadz has an `InCallService`, so Android Telecom supplies call lifecycle and control objects to the app when it is the default phone app. The inspected `CallServiceAudioDelegate` only controls mute and speaker routing. It does not provide PCM samples from the call.

Android's public documentation states that capturing cellular-call uplink/downlink through `VOICE_CALL`, `VOICE_UPLINK` or `VOICE_DOWNLINK` requires `CAPTURE_AUDIO_OUTPUT`, which is reserved for system components and is not available to ordinary third-party apps. Becoming the default dialer does not grant this privileged audio-capture permission.

Therefore, in normal third-party app distribution:

- MAYA can show the caller's number/name, call direction, call state and duration, subject to the APIs and permissions available on the device.
- MAYA can show caller reputation and supported carrier-number-verification information when a reliable data source exists.
- MAYA must not display a live AI-voice verdict for a cellular call when it has no access to the remote audio.
- Do not try to bypass this using AccessibilityService, hidden APIs, call-recording workarounds or microphone tricks.

For **MAYA Internet Calls**, the app owns the WebRTC media pipeline. It can pass remote audio frames to a separate streaming analysis component while the call is active, subject to user disclosure/consent and applicable privacy requirements.

## 4. VoiceGuard status in the known repository

The accessible `thechosenone1821-tech/bec-defence` default branch contains the Python module `raksha-code/citizen/voiceguard/voiceguard.py` and tests. The checked-in implementation is a deterministic spectral heuristic fallback. Its own module documentation says it is not a trained anti-spoofing model and cannot detect modern neural voice clones. Ordinary non-degenerate speech returns `INCONCLUSIVE`.

The current default-branch tree did not contain an Android app, a Kotlin module, a live audio transport layer, or bundled validated model weights. It is therefore not yet possible to make a code-level merge into that repository alone. The actual Android MAYA/VoiceGuard project workspace or GitHub repository is needed for the final integration.

## 5. Recommended architecture

```text
MAYA Android app (Kotlin + Jetpack Compose)
|
+-- MAYA Phone (primary; based on Amadz)
|   +-- Android Telecom InCallService
|   +-- default dialer role + ACTION_DIAL
|   +-- contacts, dial pad, call history, SIM handling
|   +-- call state + caller metadata
|   +-- MAYA LIVE cellular panel
|       +-- number reputation state
|       +-- carrier verification state (when available)
|       +-- scam-risk state from actual supported signals
|       +-- voice-analysis state = NOT_AVAILABLE for ordinary cellular calls
|
+-- MAYA Internet Calls (secondary; WebRTC)
|   +-- own signalling/authentication/call UI
|   +-- local and remote WebRTC audio tracks
|   +-- streaming frame adapter
|   +-- VoiceAnalysisEngine interface
|   +-- validated on-device anti-spoof model when supplied
|   +-- live, evidence-backed analysis state
|
+-- MAYA Protection domain (shared)
    +-- CallerIdentityRepository
    +-- NumberReputationRepository
    +-- CarrierVerificationProvider
    +-- CallRiskAggregator
    +-- MayaLiveState / sealed verdict types
    +-- Privacy and retention controls
```

Do not collapse all signals into one vague score. Keep these separate:

- **Number reputation:** known spam reports, number history and source confidence.
- **Caller verification:** supported carrier/network assertion about the calling number, where available.
- **Scam intent:** evidence in the conversation or other permitted signals; not equivalent to a spoofed voice.
- **Voice authenticity:** a validated audio model's assessment of voice characteristics; not proof of who the person is.

The UI should say `Unknown` or `Not available` rather than inventing percentages or using fake live waveforms.

## 6. Integration plan for Codex

### Phase A — Establish a clean Amadz-based Android shell

1. Clone/fork Amadz into the team's own repository and preserve its Apache-2.0 `LICENSE.txt` and required notices/attribution.
2. Treat it as the Android application foundation, not as a library pasted into the Python RAKSHA tree.
3. Rebrand package/application identifiers to the team's MAYA identifiers. Do not leave `com.talsk.amadz` as the final application ID.
4. Keep the Android Telecom `InCallService`, `ACTION_DIAL` handling and default-dialer role flow intact until verified end-to-end.
5. Inspect every permission and keep only those required for the supported phone features. Explain permissions in onboarding.
6. Replace upstream release-signing configuration with a new team-owned signing setup. Never copy the upstream signing key or credentials into the project or repository.
7. Build and install the untouched/rebranded dialer before adding VoiceGuard. Test real incoming SIM calls, outgoing SIM calls, answer, reject, hang-up, mute, speaker, hold, multi-SIM, contacts and call history.

### Phase B — Add the MAYA LIVE cellular panel

1. Add a small `MayaLiveProtectionCard` composable inside the existing `CallScreen` (not a second fake dialer window).
2. Add a `MayaLiveViewModel`/use-case layer that receives the current call metadata from the existing call session.
3. Add typed state fields for number reputation, carrier verification, scam indicators and voice-analysis availability.
4. On a normal cellular call, set voice analysis to `NOT_AVAILABLE_CELLULAR_AUDIO_RESTRICTED`; never start a pretend remote-audio recorder.
5. Add calm visual states: `Checking`, `No known reports`, `Potentially suspicious`, `Verified number information available`, `Unknown`, and `Not available` according to actual data.
6. Ensure the call screen stays usable if reputation lookup or any backend is offline. Never delay answering or ringing to wait for network lookups.

### Phase C — Connect the real VoiceGuard engine

1. Define a Kotlin interface such as `VoiceAnalysisEngine` that accepts timestamped mono PCM frames and returns typed streaming updates.
2. Do not assume the Python heuristic is a trained anti-spoofing model. Keep the output `INCONCLUSIVE` unless a real, validated model is supplied.
3. For MAYA Internet Calls, subscribe to the remote WebRTC audio track via a supported audio sink/frame adapter and forward bounded in-memory frames to the engine.
4. Keep local microphone and remote caller streams labelled separately. Never infer remote caller authenticity from only the local microphone.
5. Use bounded queues/backpressure, sample-rate conversion, channel conversion and explicit session cancellation. Stop processing immediately when the call ends or the user disables analysis.
6. Process locally by default. Do not save raw call audio. If any optional upload or storage is introduced later, make it opt-in and explain exactly what is sent and retained.

### Phase D — Test before calling it complete

Required evidence:

- Debug APK builds successfully from a clean checkout.
- MAYA can request and obtain the Android default-dialer role.
- A physical Android phone can receive and place real SIM calls through MAYA Phone.
- The actual `CallScreen` displays the MAYA panel during incoming, connecting, active, held and ended states.
- No cellular remote-audio capture is attempted or falsely reported.
- VoIP remote audio reaches the analysis adapter in a controlled test call (if VoIP is implemented).
- When the model is absent, malformed or throws, the UI reports unavailable/inconclusive rather than fake confidence.
- Offline number lookup does not break call handling.
- No upstream release key, signing passwords or private credentials are in Git history.
- Tests cover transitions, cancellation, permission denial, model failure and network failure.

---

## 7. Important upstream security and licensing notes

- Amadz declares Apache License 2.0. When redistributing or modifying it, include a copy of the licence, preserve applicable copyright/attribution notices, and mark modified files as changed as required by the licence.
- The inspected upstream Gradle configuration contains release-signing values, and the repository tree contains a committed release keystore. Do not reuse that signing material. Generate a new team-controlled keystore outside source control, load its secrets from a local untracked properties file or CI secrets, and consider the upstream signing material compromised because it is publicly exposed.
- The upstream README and current app Gradle version metadata are not perfectly aligned. Verify the exact checked-out commit and build configuration; do not blindly trust README version badges.

## 8. Codex master prompt

Use the following prompt only after opening the actual MAYA Android workspace in Codex. It is written to force repository inspection and incremental proof instead of generating a disconnected prototype.

> We are rebuilding MAYA as a real native Android phone application. Use `https://github.com/msusman1/Amadz` as the cellular phone/dialer foundation. First inspect the complete local workspace and the Amadz repository at the checked-out commit. Produce an integration map before editing.
>
> Product requirements: MAYA Phone is the primary app and must handle ordinary SIM-based incoming/outgoing calls as the user's default Android dialer. MAYA Internet Calls is a secondary optional VoIP feature. Do not create a VoIP-only app and do not make Internet Calls the primary screen.
>
> Keep Amadz's functioning Android Telecom `InCallService`, `ACTION_DIAL`, default-dialer role, call orchestration, contacts, call log, multi-SIM behaviour and working call controls. Rebrand it into MAYA, preserving required Apache-2.0 license/attribution notices. Do not copy Amadz's release keystore or signing credentials; remove upstream signing config and create a team-owned secure signing arrangement.
>
> Integrate MAYA LIVE into the existing Jetpack Compose in-call UI, using the real call session and call metadata. Create typed states for caller identity, number reputation, carrier verification, scam-risk signals and voice authenticity. Do not merge these signals into one ungrounded claim. Do not use fake demo scores or decorative fake audio activity in production.
>
> Hard Android constraint: normal third-party apps, including default dialers, do not receive cellular call uplink/downlink PCM simply because they implement `InCallService` or request microphone permission. `VOICE_CALL`/`VOICE_UPLINK`/`VOICE_DOWNLINK` require the system-only `CAPTURE_AUDIO_OUTPUT` permission. Do not attempt to bypass this restriction. For ordinary SIM calls, report voice analysis as unavailable unless a legitimate OEM/system integration is actually present. Still provide caller metadata, supported verification and number-reputation features.
>
> Optional VoIP: add MAYA Internet Calls separately using WebRTC. Only there, use the real remote audio track to feed a streaming `VoiceAnalysisEngine`. Keep local and remote tracks separate; stream bounded in-memory PCM frames; stop analysis at call end; do not store raw audio by default. The current checked-in Python VoiceGuard fallback is heuristic-only and is not a trained anti-spoof model. Do not claim AI-voice detection until an actual compatible validated model artifact, preprocessing, thresholds/calibration and evaluation evidence are available. Without that model, return INCONCLUSIVE/UNAVAILABLE.
>
> Work in phases. Phase A: rebrand/build the Amadz dialer and prove real SIM calls on a physical Android device. Phase B: add the MAYA LIVE card to the existing call screen, driven by actual call state. Phase C: add real number reputation/carrier-verification integrations with offline-safe behaviour. Phase D: add VoIP as a separate module and connect real WebRTC audio to the VoiceGuard engine only if a validated model is supplied. Write tests for all states and failures.
>
> Before coding, show the actual target app's files and what is missing. Do not delete or replace working code without explaining why. Do not report completion based on screenshots or mocked calls. Finish each phase with a clean Gradle build, tests and a physical-device test checklist. If a requirement cannot work on stock Android, state the exact platform limitation and leave the UI honestly marked unavailable rather than faking it.

---

## 9. What is still needed for the actual merge

The known `bec-defence` default branch contains Python RAKSHA/VoiceGuard code but no Android/Kotlin dialer module. To apply this integration to the real MAYA app, provide the GitHub URL of the current Codex-created Android project or upload its project ZIP. Then the target module, package IDs, existing VoiceGuard integration and build setup can be mapped against Amadz and the actual merge can be made without guessing.

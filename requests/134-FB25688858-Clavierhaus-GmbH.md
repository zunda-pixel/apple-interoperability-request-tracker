# FB25688858 — Clavierhaus GmbH

| Field | Value |
| --- | --- |
| Developer | Clavierhaus GmbH |
| Request ID | FB25688858 |
| Official page | [https://developer.apple.com/eu-interoperability-request/fb25688858/](https://developer.apple.com/eu-interoperability-request/fb25688858/) |
| Date Received | November 22, 2026 |
| Current Status | Phase I |

## Descriptive Title

Simultaneous, unprocessed capture of the iPhone’s built-in microphones for third-party apps

## Request Type

Interoperability Request

## Feature Requested

iPhone built-in microphones: simultaneous capture of two or more microphones without system signal processing

## Reason for Request

Only iOS controls the iPhone’s built-in microphones. iPhone 15 and later have four: two on the bottom edge, one at the top of the front, one in the camera bump; Apple markets those of iPhone 16 Pro as “four new studio-quality mics that preserve true-to-life recorded sounds”. iOS reads several of them at the same time for Apple’s own stereo recording in the Camera app and for Spatial Audio capture.

A third-party app cannot reach the individual microphone signals. Apple’s documented options are:

1. **AVAudioSession.Mode.measurement:** minimal processing, but “if recording on devices with more than one built-in microphone, the session uses the primary microphone”. One channel. Confirmed in our app on an iPhone 15 Plus on 22 Nov 2026: one channel at 48 kHz, no stereo polar pattern offered.
2. **The stereo polar pattern of a built-in data source:** a beamformer, in modes that apply “appropriate audio-signal processing”.
3. **AVCaptureDeviceInput.multichannelAudioMode (iOS 18 and later):** a processed stereo or spatial result, not the microphones’ own signals.

No public API delivers two or more built-in microphones unprocessed, and no app can build it: the signals never leave iOS before its processing. Only Apple can open this path. Today an iPhone user who wants unprocessed stereo must buy and plug in an external USB-C microphone, while the phone in their hand holds four.

The capability is ordinary elsewhere: on Android, our app receives both built-in microphones of a Pixel 8 Pro unprocessed in stereo through a public API (MediaRecorder.AudioSource.UNPROCESSED with AudioFormat.CHANNEL\_IN\_STEREO).

Related: a technical reference query on the same subject, submitted through this form on 23 Nov 2026 under the title “Technical reference: how iOS captures the iPhone’s built-in microphones, and unprocessed multi-microphone capture for third-party apps”.

## Product Description

1. **Clavier Tuner:** a piano tuning app for technicians, open source (Apache-2.0), on iOS (TestFlight, public beta) and Android (F-Droid, GitHub). It samples the piano’s strings, measures each string’s partials and inharmonicity from the microphone, computes the tuning’s targets for that piano, and shows every string’s partials live while the technician tunes.
2. **Clavier Tuner Plus:** the professional edition, on iOS (TestFlight, public preview) and Android (signed releases on GitHub). It adds unison tuning, a false-beat check of single strings, a list of the technician’s pianos, and Piano Video: a recording of the customer playing their piano, picture and sound in one file, as documentation for the customer.

Both are developed by Clavierhaus GmbH, Vienna, Austria, and distributed in the EU.

## How the Feature Will Be Used

1. **Measurement:** Clavier Tuner reads each string’s partials (frequencies up to several kHz) and how fast each partial decays. Gain control and noise suppression change the decay; beamforming changes the levels of the partials relative to each other. The tuning targets and the false-beat check are only valid on the unprocessed signal. Two microphones also let the app tell a string’s own beat from room reflections.
2. **Documentation:** Piano Video records the customer’s piano with the back camera, the sound as two channels from the bottom and top microphones, which stand about 15 cm apart: a spaced stereo pair that, unprocessed, gives a natural image of a large instrument. Written as uncompressed 16-bit PCM at 48 kHz in a .mov file with the picture.
3. Both use AVAudioSession / AVAudioEngine for measurement and AVCaptureSession for video. The app writes the microphones’ signals as delivered and never processes them itself.

## Where Offered

Worldwide

## Evaluation of Alternatives

Yes, all that Apple offers and all that we could build:

1. **AVAudioSession.Mode.measurement with the built-in microphone:** minimal processing, but one microphone only (“the session uses the primary microphone”). Tested in our app on iPhone 15 Plus: one channel at 48 kHz, no stereo polar pattern offered in this mode.
2. **AVAudioSession data sources with the stereo polar pattern (iOS 14 and later), in modes .videoRecording and .default:** stereo, but beamformed and processed by iOS.
3. **AVCaptureDeviceInput.multichannelAudioMode .stereo and .firstOrderAmbisonics (iOS 18 and later):** processed stereo or spatial audio, not the microphones’ own signals.
4. **Selecting individual built-in data sources (front, back, bottom) one after another:** gives one microphone at a time, never two at once.
5. **AVAudioEngine, Audio Units (RemoteIO) and Core Audio at the lowest public level:** they receive what the audio session delivers, so the same limits apply. There is no public interface below the audio session to the microphones.
6. **Our own driver:** not possible. iOS gives apps no access to audio hardware below its audio session, unlike Android, where our app reads USB audio devices through its own driver and the built-in microphones through AudioSource.UNPROCESSED.
7. **An external USB-C microphone or audio interface:** delivers unprocessed stereo and our app supports it, but it is extra hardware the user must buy and carry. It is not access to the four microphones built into the iPhone.

None of these gives an effective solution. Only Apple can provide it.

## Confidentiality

Fully available to other developers

## Additional Information

Apple’s own words, all read on 22 Nov 2026:

* **AVAudioSession.Mode.measurement:** for apps that “need to minimize the amount of system-supplied signal processing”; “if recording on devices with more than one built-in microphone, the session uses the primary microphone.” <https://developer.apple.com/documentation/avfaudio/avaudiosession/mode-swift.struct/measurement>
* **AVAudioSession.Mode.videoRecording:** “Use this mode to ensure that the system provides appropriate audio-signal processing.” <https://developer.apple.com/documentation/avfaudio/avaudiosession/mode-swift.struct/videorecording>
* Built-in microphone input consists of “physical microphones and beamformers”, each exposed as a data source; stereo is a data source’s polar pattern. <https://developer.apple.com/documentation/avfaudio/capturing-stereo-audio-from-built-in-microphones>
* AVCaptureDeviceInput.multichannelAudioMode “only takes effect when the system routes audio through the built-in microphone.” <https://developer.apple.com/documentation/avfoundation/avcapturedeviceinput/multichannelaudiomode>
* **iPhone 16 Pro:** “four new studio-quality mics that preserve true-to-life recorded sounds.” <https://www.apple.com/newsroom/2024/09/apple-debuts-iphone-16-pro-and-iphone-16-pro-max/>

Studio-quality microphones, of which a third-party app may record one unprocessed. We ask for access to all of them, unprocessed, at the same time.

Related: a technical reference query on the same subject, submitted through this form on 23 Nov 2026 under the title “Technical reference: how iOS captures the iPhone’s built-in microphones, and unprocessed multi-microphone capture for third-party apps”.

## Communications

##### November 30, 2026 — Apple to Developer

Thank you for your interoperability request.

It is currently in Phase I — Eligibility review. We will reach out via this forum if we need clarification of your request.

If we do not reach out for clarification, we will endeavor to provide you with the outcome of the initial assessment of our Phase I — Eligibility review within 20 working days of the date of your request, which does not include any public holiday as defined by the European Commission.

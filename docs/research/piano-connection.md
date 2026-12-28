# Connecting the Casio PX-S7000 to a Mac

Research for [issue 2](https://github.com/stainii/piano-learning-tool/issues/2). Checked on 2026-12-28. Nothing here was tested on the real piano.

## Answer

**Bluetooth will probably work, but Casio does not support it on a computer.** Try it first and keep a USB cable ready.

- The adaptor is the **WU-BT10**. It comes with the PX-S7000.
- Casio's FAQ says you cannot use it on a personal computer.
- One PX-S7000 owner reports that it works on an M1 MacBook, for MIDI in and out. They paired it in Audio MIDI Setup.
- **Chrome and Edge** should see it through Web MIDI once macOS is connected. Firefox should too, with limits. Safari has no Web MIDI.
- **USB** is the supported route on a Mac.

The labels used below:

- **Confirmed:** a primary source says so.
- **User report:** someone says it worked or failed for them.
- **Inferred:** our conclusion from the sources.
- **Test:** only the real piano can tell.

### Limits of this research

- Casio's main website refused automated reading. Claims marked † come from search engine extracts of the linked Casio page, not from the full page.
- This includes the [MIDI Implementation for the PX-S6000/PX-S7000](https://www.casio.com/content/dam/casio/global/support/manuals/electronic-musical-instruments/pdf/008-it/p/PX-S6000_midi_implementation_IT.pdf). Open it by hand before relying on exact values.
- The user's guide was read as Casio's text on ManualsLib. Page numbers are ManualsLib's.

## Bluetooth on the Mac

### What the sources say

| Claim | Status |
|---|---|
| The WU-BT10 is included and supports Bluetooth 5.0, audio (A2DP) and MIDI over Bluetooth Low Energy ([Casio product page](https://www.casio.com/europe/electronic-musical-instruments/product.PX-S7000BKSET/)†) | Confirmed |
| It cannot be used on a personal computer ([Casio FAQ](https://www.casio.com/intl/support/electronic-musical-instruments/faq/category.electronic-musical-instruments@features@external-devices/)†) | Confirmed as Casio's position |
| It works with a PX-S7000 and an M1 MacBook, in and out, in Ableton ([Casio Music Forums, 2024](https://www.casiomusicforums.com/index.php?/topic/24780-midi-over-bluetooth/)) | User report |
| It works with a PX-S1100 and a MacBook. At first it was connected but sent no notes. The owner did not know what fixed it ([Steinberg forum, 2025](https://forums.steinberg.net/t/why-does-cubase-not-recognize-my-casio-midi-keyboard-via-wu-bt10-bluetooth-adaptor/987091)) | User report |
| It does not work for MIDI with any PC or Mac ([Thomann review, 2021](https://www.thomannmusic.com/casio_wu_bt10.htm)) | User report, contradicts the two above |

macOS can connect to standard Bluetooth Low Energy MIDI devices ([Apple](https://support.apple.com/guide/audio-midi-setup/ams33f013765/mac)). Casio lists that same standard for the adaptor. This explains why it can work without Casio's support (inferred).

### How to pair

Casio gives no Mac steps. These combine Casio's steps for phones with Apple's steps for the Mac.

1. Plug the WU-BT10 into the piano's **USB Type A** port ([guide, p. 148](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=148)).
2. Check that wireless is on. It is on by default. Choose "04 Listening"; F1 (ADPTR) shows in brackets when it is on ([guide, p. 146](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=146)).
3. Close Casio's app on any phone or tablet, so it does not take the connection (precaution, inferred).
4. On the Mac, open **Audio MIDI Setup**. Choose Window > Show MIDI Studio, then Configure Bluetooth ([Apple](https://support.apple.com/guide/audio-midi-setup/ams33f013765/mac)).
5. Select **WU-BT10 MIDI** and click Connect. Casio uses this name on phones. The name on a Mac needs a test.
6. Look for the wireless indicator at the top right of the piano's panel.

- **Driver or app:** the PX-S7000 owner's report mentions none. Casio's guide asks for its app on phones and tablets only.
- **Pairing mode:** Apple asks you to put the device in pairing mode. Casio's MIDI steps have no such mode. Do not use "Audio Pairing" for MIDI.
- **Reconnecting:** Casio says to reconnect each time you use its app. Whether macOS reconnects by itself needs a test.

### Audio and MIDI are separate

- Audio has its own procedure, "Audio Pairing" ([guide, p. 149](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=149)). It uses the name "WU-BT10 AUDIO". Confirmed.
- The app needs only the MIDI connection.
- Casio warns that using both at once can make MIDI unstable ([guide, p. 148](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=148)). Leave Bluetooth audio disconnected.

## USB on the Mac

- Connect the piano's **USB Type B** port with an ordinary A-B cable. Select **CASIO USB-MIDI** in the software ([guide, p. 157](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=157)). A Mac with only USB-C ports also needs an adapter or a C-to-B cable.
- Casio lists macOS 14, 15 and 26 as compatible, without a special driver ([Casio](https://support.casio.com/en/support/osdevicePage.php?cid=008002001)). The page is not specific to this model. It does not list macOS 27.
- Never connect Bluetooth MIDI and USB MIDI at the same time ([guide, p. 153](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=153)). Unplug one before using the other.
- USB MIDI stops while the piano plays back a song ([guide, p. 157](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=157)).

## Browsers

| Browser on macOS | Web MIDI | Notes |
|---|---|---|
| Chrome | Yes, from version 43 ([MDN data](https://raw.githubusercontent.com/mdn/browser-compat-data/main/api/MIDIAccess.json)) | Asks for permission since version 124 ([Chrome](https://developer.chrome.com/blog/web-midi-permission-prompt)) |
| Edge | Yes, from version 79 ([Can I use](https://caniuse.com/midi)) | Built on Chromium, like Chrome |
| Firefox | Yes, from version 108 ([release notes](https://www.firefox.com/en-US/firefox/108.0/releasenotes/)) | Uses a site permission add-on. A Mozilla developer says localhost is exempt ([bug 1752906](https://bugzilla.mozilla.org/show_bug.cgi?id=1752906)). On macOS it misses devices connected after it starts ([bug 1802149](https://bugzilla.mozilla.org/show_bug.cgi?id=1802149), still open) |
| Safari | No ([WebKit bug 107250](https://bugs.webkit.org/show_bug.cgi?id=107250), still open) | A third-party extension adds it ([Can I use](https://caniuse.com/midi)) |

**Does Bluetooth make a difference?**

- Chromium lists every source and destination from Core MIDI, the macOS MIDI system. It has no Bluetooth filter, and it notices devices that come and go ([Chromium source](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/media/midi/midi_manager_mac.cc)). Confirmed.
- Firefox uses the [midir library](https://searchfox.org/mozilla-central/source/dom/midi/midir_impl/Cargo.toml), which also [uses Core MIDI](https://github.com/Boddlnagg/midir). Confirmed.
- So a piano that is connected in Audio MIDI Setup should appear in these browsers like a USB one (inferred). We found no report of this exact piano, adaptor and browser together. Test it.

Web MIDI needs a secure page. `http://localhost` counts as secure ([MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)).

**Advice:** support Chrome and Edge first.

## Delay and jitter

Delay is how late a note arrives. Jitter is how much that delay varies.

**The standard.** Bluetooth MIDI sends data at fixed intervals. A device must ask for 15 ms or less. Each message carries a 1 ms timestamp, and the specification warns that wireless delays can rise without warning ([BLE-MIDI 1.0, copy of the specification](https://www.hangar42.nl/wp-content/uploads/2017/10/BLE-MIDI-spec.pdf)).

**Measurements.** A [2019 paper](https://nime.org/proceedings/2019/nime2019_paper006.pdf) measured other hardware, not Casio's:

| Test | Wired | Bluetooth |
|---|---|---|
| Sensor to sound, simple device | 4.1 ms, spread 0.4 ms | 7.5 ms, spread 1.8 ms |
| Sensor to sound, the authors' own device | 6.2 ms, spread 0.35 ms | 19.1 ms, spread 2.7 ms |
| Round trip between two Macs | 4.3 ms, spread 2.2 ms | 29.9 ms, spread 15.0 ms |

- Spread is the standard deviation.
- The authors estimate about 12 ms extra one way in the two-Mac test.
- They saw macOS use an interval of 11.25 ms.
- The PX-S7000 owner noticed some lag, but could still play live ([forum](https://www.casiomusicforums.com/index.php?/topic/24780-midi-over-bluetooth/)). They gave no numbers.

**What this means for the app** (inferred from those numbers):

- **Right and wrong notes:** the extra delay does not matter. The order of notes and a screen that reacts some 10 to 30 ms later are good enough. Judge a chord within a time window, not by exact arrival.
- **Capture with a metronome:** probably fine at slow tempos. At 60 beats per minute, a sixteenth note lasts 250 ms. A fixed delay can be measured and subtracted. Jitter cannot, but rounding to the beat grid absorbs it.
- **Metronome sound:** the delay of the computer's own sound output also counts. Do not play the metronome over Bluetooth audio. Calibrate once per connection.
- **Sound while playing:** the piano makes its own sound, so the player hears no Bluetooth delay.
- **Timestamps:** use the time on the Web MIDI event, not the time your code runs. The [Web MIDI specification](https://www.w3.org/TR/webmidi/) defines it as the time the system received the message. Whether macOS uses the Bluetooth timestamps to correct jitter needs a test.

## What the piano sends

Sources: the [MIDI chart, p. 189](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=189), the [MIDI settings, p. 145](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=145), and Casio's [MIDI Implementation](https://www.casio.com/content/dam/casio/global/support/manuals/electronic-musical-instruments/pdf/008-it/p/PX-S6000_midi_implementation_IT.pdf)†.

| Message | What we found | Status |
|---|---|---|
| Notes | Note on and note off. A note off can also arrive as note on with velocity 0. Handle both | Confirmed |
| Velocity | 1 to 127 | Confirmed |
| High-resolution velocity | Extra detail in controller 88. Sent only when "Hi-Reso MIDI Out" is on. The app can ignore it | Confirmed† |
| Damper pedal | Controller 64, with continuous values from 0 (off) to 127 (full). So it includes half-pedal | Confirmed†, test the values |
| Sostenuto pedal | Controller 66 | Confirmed |
| Soft pedal | Controller 67: off, half or full. Half starts at 64, full at 102 | Confirmed†, test the values |
| Channel | Channel 1 by default. "Keyboard Ch" sets 1 to 16 | Confirmed |
| Layers and split | Other parts can send on other channels. Use one plain piano sound, without layer or split | Inferred from the part table† |
| Active sensing | The chart text was scrambled, but seems to say it is not sent. The older PX-S1000/PX-S3000 does send it† | Not settled, test |

- Half-pedal needs the included three-pedal unit in the PEDAL UNIT jack ([guide, p. 65](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=65) describes it).
- Ignore active sensing (`0xFE`) and any message the app does not know. Then the open question does no harm.

**Is it different over Bluetooth?** We found no Casio text that says so. Bluetooth MIDI carries ordinary MIDI messages, so they should be the same (inferred). Compare both connections on the real piano.

## Can the app play the piano?

**Yes, the piano accepts notes.** The [MIDI chart](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=189) lists received notes and velocity. The guide says music software can send MIDI to the piano ([p. 156](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=156)). Confirmed.

- Web MIDI can send notes now or at a set time ([specification](https://www.w3.org/TR/webmidi/)).
- Received notes play on separate parts, one per channel 1 to 16†. So they may not use the sound chosen on the panel. The app may need to choose a piano sound first. Test this.
- Over Bluetooth, the PX-S7000 owner saw the adaptor as an output too (user report). They did not say that they played notes back.
- Always send a note off for each note on. A dropped connection could leave a note sounding (inferred).
- Keep "Local Control" on. When it is off, the keys make no sound ([guide, p. 145](https://www.manualslib.com/manual/2867669/Casio-Privia-Px-S7000.html?page=145)).

## Checklist for the real piano

Write down the macOS and browser versions first.

**Connect**

1. [ ] With USB unplugged, plug in the WU-BT10 and pair it in Audio MIDI Setup. Note the name shown.
2. [ ] Open a Web MIDI page on localhost in Chrome. Check that the piano is listed as input and output.
3. [ ] Play some notes. If it is connected but silent, disconnect and connect again, then restart the browser.
4. [ ] Turn the piano off and on, and let the Mac sleep. Does it reconnect by itself?
5. [ ] Disconnect Bluetooth, connect USB and repeat steps 2 and 3.

**Messages: log the raw data over both connections**

6. [ ] Play soft and loud notes. Check velocity, note offs and the channel.
7. [ ] Press each pedal slowly. Does controller 64 pass through many values? Which values does controller 67 give?
8. [ ] Leave the piano untouched for 10 seconds. Does `0xFE` arrive?
9. [ ] Turn "Hi-Reso MIDI Out" on and off. Does controller 88 appear and disappear?

**Timing**

10. [ ] Play fast repeated notes and big chords for five minutes. Are notes missing or stuck?
11. [ ] Let the piano play a steady arpeggiator pattern, if it sends one over MIDI. Compare the spread of the intervals over Bluetooth and USB.
12. [ ] Play quarter notes with the metronome at 60. Compare the average offset and the spread.

**Send back**

13. [ ] Send middle C for one second on channel 1. Does it sound, and with which sound?
14. [ ] Check that the sent note does not come back as input.

**Decide:** use Bluetooth if steps 2, 3, 10 and 13 pass and the timing in step 12 is close to USB. Otherwise use USB.

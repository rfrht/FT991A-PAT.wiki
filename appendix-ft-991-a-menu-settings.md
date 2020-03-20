# FT-991/A Main Menu Settings
I have found that the transceiver manual is um... Less than friendly, let's say.

This intends to be an easy-to-understand with a practical focus on 991/A menu and functionalities.

## Table of Contents

| The menu items are grouped | In approximate function groups |
| --- | --- |
| [Menu 1 - Front-End signal treatment](#menu-1) | [Menu 2 - Digital Signal Processing and filtering](#menu-2) |
| [Menu 3 - Miscellaneous](#menu-3) | [Menu 4 - CW Functions](#menu-4) |
| [Menu 5 - Power & Gain Settings](#menu-5) | [Menu 6 - Ancillary Tuning options](#menu-6) |
| [Menu 7 - FM Functions](#menu-7) | [Menu 8 - C4FM functions](#menu-8) |
| [Menu 9 - Pre-recorded playback messages](#menu-9) | [Menu 10 - Bottom Row Configuration Menu](#menu-10) |

***

# Menu 1
Front-End signal treatment

| [NAR/WIDE](#narwide) | [NB](#nb) | [AGC](#agc) | [5/10Hz](#510-hz) |
| --- | --- | --- | --- |
| [<= BACK](#menu-10) | **[ATT](#att)** | **[IPO](#ipo)** | [FWD =>](#menu-2) |

## NAR/WIDE
* **WHAT:** This toggles your transceiver receiving front-end width, from narrow or wide.
* **AVAILABLE OPTIONS:** W (wide) or N (narrow)
* **RX or TX?** RX
* **WHICH MODE?** All modes except C4FM
* **WHEN TO USE** While the "Wide" (W) will be more comfortable for listening for signals, there may be times where you have a strong neighbouring throwing some signal in your passband. Move it to Narrow (N), so you can (try to) escape the interfering signal. Also, if you are DXing, you might want to use an narrower bandwidth, because with narrower signal, you also get less noise to cope with.
* **CAVEAT:** Use this setting in tandem with the [WIDTH](#width) function, so if you are using phone modes the narrow audio won't be too... Narrow. Also, if you are doing SSB and the audio reception might sound too tight, you might have unintentionally entered the "N" mode. Switch back to "W" mode.

## NB
* **WHAT:** This is the noise blanker. What is a noise blanker? It is a filter that wipes out quick spikes/impulse noise, like electric fence clicking, car ignition, brushed motors
* **AVAILABLE OPTIONS:** On or Off.
* **RX or TX?** RX
* **WHICH MODE?** All except FM & C4FM
* **WHEN TO USE:** If you hear some repetitive clicking, give NB a go!
* **CAVEAT:** This is also useful in SSB digital modes. And do not mistake with [DNR](#dnr).

## AGC
* **WHAT:** This is the Automatic Gain Control. Seriously, what's that? The AGC controls the gain (doh) of the receiving stage of your equipment. Let an example, you are having an contact with that hard to copy station and then all of sudden, you get some S9+ static crash - the signal goes away and takes some time so you can hear the station again. That's the AGC slowly recovering from the spike, gradually increasing the gain until it get to the signal. That's the `Slow` behaviour. Now, if your AGC is set to `Fast`, the AGC recovers way faster and you will get to the signal in a shorter time. However, the fast tends to be uncomfortable in SSB listening when the participants have fair or better signal, moving the signal back to noise floor quickly and making noisier pauses.
* **AVAILABLE OPTIONS:** Auto, Fast, Mid, Slow.
* **RX or TX?** RX
* **WHICH MODE?** CW, SSB, AM
* **WHEN TO USE:** If doing phone, leave it in `Auto` or `Slow` - Unless you are doing DX or hard to copy station, then the `Fast` is an must.
* **CAVEAT:** The default `Auto` setting will define Fast for Digital / CW and `Slow` for SSB.

## 5/10 Hz
* **WHAT:** This is the Clarifier minimum adjustment step.
* **AVAILABLE OPTIONS:** 10 Hz, 5 Hz
* **RX or TX?** RX
* **WHICH MODE?** SSB and CW.
* **WHEN TO USE:** If you have golden ears, use 5 Hz steps. Otherwise 10 Hz is ought be good nuff for ya.
* **CAVEAT:** --

## ATT
* **WHAT:** This function enables the Attenuator. Reduces the receiving signal by 4 S-units in the meter (-12 dB).
* **AVAILABLE OPTIONS:** On, Off
* **RX or TX?** RX
* **WHICH MODE?** All modes, but HF-6m only. Not available in 144 or UHF.
* **WHEN TO USE:** It is useful to defend from a very strong signal, potentially overloading your front-end. In the manual, there's a caveat stating that the Attenuator is also useful if you have more than 3 S-units of fluctuation in your noise floor (QRN, etc.). Otherwise, you will want the attenuator to `Off`.
* **CAVEAT:** If you need to attenuate a signal, ensure that you don't have any preamplifier active - Ensure that the [IPO](#ipo) function is in the `IPO` setting. If you see the `AMP1` or `AMP2` marking in display, move it back to `IPO` first. Doesn't make much sense to attenuate what you are amplifying beforehand...

## IPO
* **WHAT:** That's an horrid and counter-intuitive name for an very common feature: Signal Amplifier.
* **AVAILABLE OPTIONS:** IPO (Amplifier off), AMP1 (Almost quadruplicates the signal, +10 dB gain), AMP2 (Almost 7-fold amplification of a signal, +20 dB gain)
* **RX or TX?** RX
* **WHICH MODE?** All modes, but HF-6m only. Not available in 144 or UHF.
* **WHEN TO USE:** Do you have a **noise floor** (noise floor: The amount of signal you get in idle band, without anyone transmitting) less than S0? Hit `AMP1`. Is the noise floor still under S1? You are blessed - hit `AMP2`!!!! Otherwise, your noise floor already greater than S1? Use it in `IPO`.
* **CAVEAT:** I found amplifiers to be useful in digital modes, even with noise floor higher than S1. Also, remember that when you are amplifying a signal, you are *also amplifying the noise* - It will *hardly* make your target signal more audible! Counter-act with filters, RF Gain, something else - the preamp won't make the miracle happen. Also, don't use amplifiers with the [attenuator](#att) turned on, because... Well, defeats the purpose.

# Menu 2
Digital Signal Processing and filtering

| [NOTCH](#notch) | [CONT](#cont) | [DNR](#dnr) | [DNF](#dnf) |
| --- | --- | --- | --- |
| [<= BACK](#menu-1) | **[SHIFT](#shift)** | **[WIDTH](#width)** | [FWD =>](#menu-3) |

## NOTCH
* **WHAT:** This is a special kind of filter that blanks out a narrow part of a signal.
* **AVAILABLE OPTIONS:** Off, 10 to 3200 Hz. Use with "Multi" encoder.
* **RX or TX?** RX
* **WHICH MODE?** CW, SSB, AM
* **WHEN TO USE:** Very but *VERY* useful in digital modes. In phone mode, it is supplanted by the [DNF](#dnf) function (see link). Enable it to knock-out the interfering signal. Works better if you have a visualization of the interfering signal, otherwise you will have to seek turning the multi encoder until you get rid of the offending beat/signal.
* **CAVEAT:** This is **GREAT** to defend from a strong signal in FT-8! Check [this article](https://forums.qrz.com/index.php?threads/a-few-ft-8-trickery-for-yaesu-and-other-radios.673842/). Ensure to have your menu setting `114 - IF Notch Width` set to `NARROW`.

## CONT
* **WHAT:** Contour is an Yaesu Special filter that differently from a Notch filter that kills an target signal, the contour only slightly attenuate around the target receiving audio frequency.
* **AVAILABLE OPTIONS:** Off, 10 to 3200 Hz. Use with "Multi" encoder.
* **RX or TX?** RX
* **WHICH MODE?** CW, SSB, AM
* **WHEN TO USE:** Do you know that strident audio from some operator? You can enable Contour filter, tune it around and make that signal sound a bit better and least harsh.
* **CAVEAT:** Not of super duper use in Digital modes. More useful in phone modes.

## DNR
* **WHAT:** This is one of the finest functions of this equipment: The Digital Noise Reducer. The task is performed by the radio's DSP (Digital Signal Processor) and the aim is to remove as much as possible the shhhhhhhhhhhhhh noise from a signal.
* **AVAILABLE OPTIONS:** Off, 1-15. Use with "Multi" encoder.
* **RX or TX?** RX
* **WHICH MODE?** AM, SSB, CW
* **WHEN TO USE:** Nice to make your receiving less tiring, getting rid of the regular band noise. The settings 1-15 are actually different DSP *programs*. Start with 1, stick to the one that yields the most comfortable receiving. Do *not* use in digital modes!
* **CAVEAT:** This is not an signal maker or an miraculous godsend: If the target signal is pretty marginal and close to the noise level, you will definitely hear the "bubblish" or "waterish" audio. Because, the DSP just doesn't have enough signal to filter out, it confounds the signal and noise level. The solution? Better antenna.

## DNF
* **WHAT:** Digital Noise Filter, AKA Autonotch, is one of my favourite settings of this radio. When enabled, it "listens" to what you are receiving, and if is there any beats / carrier / beep / tune, the DNF will intercept and kill that signal off. Automagically. Yea.
* **AVAILABLE OPTIONS:** On, Off
* **RX or TX?** RX
* **WHICH MODE?** AM, SSB, CW
* **WHEN TO USE:** Do you know those operators that tune over the active frequency? Yes, those uneducated and pesky ones. Just hit DNF and get rid of them. Like magic. Unfortunately, it can't zero out whistles. Dang.
* **CAVEAT:** 

## SHIFT
* **WHAT:** The shift function "shift" your receiving bandpass to above or below (or left or right), narrowing your signal.
* **AVAILABLE OPTIONS:** -1200 Hz, 0 (no shift, disabled), +1200. Hz Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** AM, SSB, CW
* **WHEN TO USE:** The primary use is to defend from an adjacent signal over the lower or higher edge of your receiving signal. Use shift to dodge this interfering signal.
* **CAVEAT:** This is also useful to make the receiving less tiring, irrespective of having or not an interfering signal - Using the shift and making the signal a bit more 'bassy' might make your reception a bit more comfortable. This option is quicker than reducing the audio [bandwidth](#width)

## WIDTH
* **WHAT:** Reduces the receiving Audio/signal Bandpass. The larger, more detailed (or full, or rich, or heavy) the audio (and more interference too), the narrow, less detail (and less interference) too.
* **AVAILABLE OPTIONS:** Varies with each mode. For example sake, in SSB in [Narrow](#narwide) mode goes from 200-1800 Hz, while in [Wide](#narwide) the bandpass goes from 1800-3200 Hz. Use with "Multi" encoder.
* **RX or TX?** RX
* **WHICH MODE?** SSB, CW, RRY/PSK
* **WHEN TO USE:** If you are receiving strong phone signals, you will want it as wide as possible. When working that challenging signal, move it to narrow and set a according bandwidth to the minimum copyable signal.
* **CAVEAT:** In CW mode you will want it as narrow as possible.

# Menu 3
Miscellaneous 

| [MOX](#mox) | [VOX](#vox) | [APF](#apf) | [MONI](#moni) |
| --- | --- | --- | --- |
| [<= BACK](#menu-2) | **[MIC-EQ](#mic-eq)** | **[PROC](#proc)** | [FWD =>](#menu-4) |

## MOX
* **WHAT:** "Manual Operation Transmit" puts the radio in a locked transmission mode. It can be the poor's man remote PTT, hold the radio in transmit mode while you sweep the band checking the VSWR, etc.
* **AVAILABLE OPTIONS:** Off, On
* **RX or TX?** TX
* **WHICH MODE?** All modes
* **WHEN TO USE:** Testing, activating in long transmission ragchew
* **CAVEAT:** If you put the radio in Mox mode in SSB without modulating anything, it will transmit 0W power, because differently from CW, AM or FM, there's no carrier in SSB mode! So no talk, no power. You talk, you emit power. CW, FM or AM, conversely, will emit power, irrespective of having you talking or not.

## VOX
* **WHAT:** "Voice Operator Transmit" is a very convenient mode - it will kick in the transmission automatically if it detects you talking. Conversely, it ends transmission if it detects mute time.
* **AVAILABLE OPTIONS:** Off, On
* **RX or TX?** TX
* **WHICH MODE?** All modes
* **WHEN TO USE:** That's for the lazy, and lazy is good. If you have an microphone close to you, and you don't want to bother on PTT, just enable Vox, start talking and the equipment does the magic. Be sure to configure it properly the trigger level in Menu `143 - Vox Gain` and the trailing grace period in Menu `144 - Vox Delay`.
* **CAVEAT:** It is super useful for digital modes that doesn't have PTT control. You feed the audio, poof, the radio transmits. If you are feeding audio via the USB port, ensure to set the Menu `142 - Vox Select` to `Data`. [More details here](https://forums.qrz.com/index.php?threads/going-software-defined.650584/#post-5131572), check the "Radio Config" section (there's a number of other settings to be done too). Also ensure you don't have any nearby TV, stereo, other radios, your significant one (especially when picking up a fight or intimate moments) with Vox activated. Otherwise, you will certainly have assured audience.

## APF
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** Tune function
* **WHICH MODE?** CW
* **WHEN TO USE:** 
* **CAVEAT:** 

## MONI
* **WHAT:** Monitor - plays back in audio output the actual audio that is being modulated and sent to the radio transmit block.
* **AVAILABLE OPTIONS:** Off, 0-100. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** AM, SSB, Digital
* **WHEN TO USE:** The MONI function is very useful for check what you are actually putting the radio to transmit. So you can check how are you sounding, the equalization, the processor level, etc. The down point is that... Well, as you speak you don't have much of an ability to hear yourself properly. The 0-100 level sets how loud will be the feedback.
* **CAVEAT:** Use headphones - this will help a bit, instead of using the radio's speaker. 

## MIC-EQ
* **WHAT:** Microphone Equalization.
* **AVAILABLE OPTIONS:** Off, On
* **RX or TX?** TX
* **WHICH MODE?** AM, SSB
* **WHEN TO USE:** On voice modes. This is one nice feature, but will require time and patience to get this set properly. Adjust your audio settings in Config Menu clauses `119` to `127`. EQ on, equalizer actuating as per the aforementioned configurations. EQ off, flat equalization, no audio transformation.
* **CAVEAT:** The best way to equalize your audio is to do it real time with an remote SDR over the web. So you adjust, you talk, and hear from the web SDR your signal. Use an headphone for best results!!! The MIC-EQ has no effect in audio fed by the rear RTTY/Data or USB port.

## PROC
* **WHAT:** Speech Processor
* **AVAILABLE OPTIONS:** Off, 1-99. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** AM, SSB
* **WHEN TO USE:** Useful in phone modes. Adds "punch" or "talk power" to your modulation, by a number of audio processing techniques performed by the transceiver's DSP. If you are really curious how speech processors work, check [this datasheet](https://www.analog.com/media/en/technical-documentation/obsolete-data-sheets/SSM2165.PDF).
* **CAVEAT:** Too much compression is no good. Do your test audio transmission, set your [Meter](#meter) to `COMP`, tune the multi encoder to set the level and monitor the transmit bar - Ideally, this should be only *peaking* the -20dB position.

# Menu 4
CW Functions

| [ZIN](#zin) | [SPOT](#spot) | [PITCH](#pitch) | [KEYER](#keyer) |
| --- | --- | --- | --- |
| [<= BACK](#menu-3) | **[BK-IN](#bk-in)** | **[SPEED](#speed)** | [FWD =>](#menu-5) |

## ZIN
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** CW
* **WHEN TO USE:** 
* **CAVEAT:** 

## SPOT
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** CW
* **WHEN TO USE:** 
* **CAVEAT:** 

## PITCH
* **WHAT:** 
* **AVAILABLE OPTIONS:** Use with "Multi" encoder.
* **RX or TX?** 
* **WHICH MODE?** 
* **WHEN TO USE:** 
* **CAVEAT:** 

## KEYER
* **WHAT:** Toggles your CW encoder between regular key or iambic (keyer).
* **AVAILABLE OPTIONS:** On / Off
* **RX or TX?** TX
* **WHICH MODE?** CW
* **WHEN TO USE:** If you have an iambic paddle, set keyer to `On`. Otherwise if you have straight/standard key, leave it on `Off`.
* **CAVEAT:** Is your transceiver producing a series of beeps in your straight key? Set KEYER to `Off`! Your iambic paddle is only sending a continuous beep? Set KEYER to `On`!

## BK-IN
* **WHAT:** Binds your CW key to the transmit stage.
* **AVAILABLE OPTIONS:** Off, On
* **RX or TX?** TX
* **WHICH MODE?** CW
* **WHEN TO USE:** You can actually use your transceiver to practice/test CW! Set BK-IN mode to `Off` and you will hear the beep feedback normally, without transmitting. When you are good to transmit, mark it `On` and then it will transmit your code.
* **CAVEAT:** Are you encoding and the radio is not transmitting? Check BK-IN and move it from `Off` to `On`!

## SPEED
* **WHAT:** Defines the [Keyer](#keyer) encoding speed in words per minutes (WPM).
* **AVAILABLE OPTIONS:** 4 - 60 WPM. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** CW
* **WHEN TO USE:** Only relevant if you have enabled the built-in [Keyer](#keyer) and have it in iambic mode.
* **CAVEAT:** ---

# Menu 5
Power & Gain Settings

| [METER](#meter) | [RF PWR](#rf-pwr) | [MIC GAIN](#mic-gain) | [SWEEP](#sweep) |
| --- | --- | --- | --- |
| [<= BACK](#menu-4) | **[DT GAIN](#dt-gain)** | **[CH DIAL](#ch-dial)** | [FWD =>](#menu-6) |

## METER
* **WHAT:** This function changes the meter measurements during a transmission.
* **AVAILABLE OPTIONS:** Below are the options:
    * PO - Power output
    * ALC - Automatic Level Control.
    * SWR - Standing Wave Ratio
    * COMP - Speech processor compression level
    * IDD - TX stage current draw
    * VDD - TX stage voltage
* **RX or TX?** TX
* **WHICH MODE?** All modes
* **WHEN TO USE:** During transmissions :-)
* **CAVEAT:** A few notes about meters:
    * ALC - It is constant in FM, C4FM, AM and CW modes. It is very useful for SSB phone or digital modes. For SSB Phone, you will want the ALC level as ahead as possible inside the blue bar (ends around S9), without letting it move more than +10. For your digital modes, you will get more success on sending your signals with ALC between S2-4. *Do monitor your ALC mode in digital modes!*
    * COMP - Use it when calibrating the [Processor Gain](#proc). Let peaks reach 20dB, don't let exceed.

## RF PWR
* **WHAT:** Transmit Power
* **AVAILABLE OPTIONS:** 5-100W HF-6m (AM: 40W); 5-50W 144 & 430. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** All modes
* **WHEN TO USE:** Set the proper transmit power.
* **CAVEAT:** Monitor your TX power in tandem with ALC. If ALC is way back, that means that the transceiver is underdriven, needing more gain - or SWR too high! Ensure to [monitor](#meter) it properly.

## MIC GAIN
* **WHAT:** Front Mic port gain
* **AVAILABLE OPTIONS:** 1-100. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** All modes but CW
* **WHEN TO USE:** In SSB, use it in tandem with [ALC](#meter) monitor. Check the link reference for proper Mic gain level.
* **CAVEAT:** You might have different mic gain levels for data modes, SSB, FM or even different bands.

## SWEEP
* **WHAT:** Ah, the pesky sweep. This controls the spectrum waterfall. Keep reading.
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** RX
* **WHICH MODE?** All modes
* **WHEN TO USE:** If you touch it quickly, it will stop the signal waterfall. To resume it, push and hold until you hear two beeps.
* **CAVEAT:** If your waterfall is stuck, it is because you probably hit by accident (or tried) the Sweep button accidentally. Push and hold it to resume your signal waterfall.

## DT GAIN
* **WHAT:** Similarly from [MIC GAIN](#mic-gain), this functionality controls the gain in the rear ports of the radio: The RTTY/Data DIN connector or the USB port. Those are controlled by DT GAIN.
* **AVAILABLE OPTIONS:** 1-100. Use with "Multi" encoder.
* **RX or TX?** TX
* **WHICH MODE?** All modes but CW
* **WHEN TO USE:** If you are using SSB Digital modes, use it in tandem with [ALC](#meter) monitor.
* **CAVEAT:** If you feed your voice audio from the rear USB coming from a computer, this is where you should adjust the gain, instead of [Mic Gain](#mic-gain)

## CH DIAL
* **WHAT:** One of my hottest and favourite: Super fast tuning using the Multi encoder
* **AVAILABLE OPTIONS:**
    * SSB, CW: 1 kHz, 2.5 kHz, 5 kHz
    * FM, C4FM: 5 kHz, 6.25 kHz, 10 kHz, 12.5 kHz, 15 kHz, 20 kHz, 25 kHz
    * AM: 2.5 kHz, 5 kHz, 9 kHz, 10 kHz, 12.5 kHz, 25 kHz
* **RX or TX?** Tune function
* **WHICH MODE?** All modes
* **WHEN TO USE:** I like tuning around in HF band using the CH Dial function, usually in 1 kHz step instead of the main VFO. Quicker movement. Push CH.DIAL, your display will show the `CH-D` indication and turn the encoder to tune to the desired signal.
* **CAVEAT:** If you enable the `FAST` function in the radio, the steps are multiplied by 10.

# Menu 6
Ancillary Tuning options

| [HOME](#home) | [SQL](#sql) | [MCH](#MCH) | [GRP](#grp) |
| --- | --- | --- | --- |
| [<= BACK](#menu-5) | **[DEC/DEL](#decdel)** | **[SCAN](#scan)** | [FWD =>](#menu-7) |

## HOME
* **WHAT:** Recalls the Home frequency to the VFO
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** Tune function
* **WHICH MODE?** All modes
* **WHEN TO USE:** This serves as a shortcut for recalling an favourite channel. Hit `HOME` and your radio moves back to it.
* **CAVEAT:** How do you set the Home Frequency:
    1. Push the `HOME` button
    2. Push the `BAND` rubber button and select the `ENT` (lower right corner of display)
    3. Type the desired frequency and hit `ENT`

## SQL
* **WHAT:** That controls the squelch level.
* **AVAILABLE OPTIONS:** 0-100. Use with "Multi" encoder.
* **RX or TX?** RX
* **WHICH MODE?** All Modes
* **WHEN TO USE:** Mostly in AM or FM. In SSB usually you leave it in `0` setting.
* **CAVEAT:** If your squelch level is too tight, you may not be able to receive C4FM! Ensure that the squelch is adjusted sufficiently to open in the presence of the C4FM signal.

## MCH
* **WHAT:** Sets the Multi Encoder to scroll **Memory** channels
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** Tune function
* **WHICH MODE?** All modes
* **WHEN TO USE:** Pay attention here.
    1. Use only if you have memories set in your equipment;
    2. If you have memories and want to scroll them, **first enter the Memory mode** by pushing the `V/M` button.
    3. And then use the encoder to scroll throught the memories.
* **CAVEAT:** If your radio has the `MCH` mode active (see in display), you are in VFO mode (instead of memory) and you turn the Multi encoder, expect for a pain in the ass. To exit this mode, press the `F M-List` button and set the multi to something else, like [CH Dial](#ch-dial), otherwise it will get back to presenting a list of channels in the display.

## GRP
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** All modes
* **WHEN TO USE:** 
* **CAVEAT:** 

## DEC/DEL
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** All modes
* **WHEN TO USE:** 
* **CAVEAT:** 

## SCAN
* **WHAT:** Engages scan mode.
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** RX
* **WHICH MODE?** All modes
* **WHEN TO USE:** If you want to scan the band or the memories for activity
* **CAVEAT:** If you are in [MCH](#mch) mode and hit scan, the scan will be performed in the memories. Exit `MCH` if you want to scan the band. Ensure to set a proper [Squelch](#SQL) level for an enjoyable scan.

# Menu 7
FM Functions

| [RPT](#rpt) | [REV](#rev) | [SQL OFF](#sql-off) | [T.CALL](#tcall) |
| --- | --- | --- | --- |
| [<= BACK](#menu-6) | **[TONE/DCS](#tonedcs)** | **[MUTE](#mute)** | [FWD =>](#menu-8) |

## RPT
* **WHAT:** Selects the shift direction (above or below frequency) for proper repeater configuration.
* **AVAILABLE OPTIONS:** Simp, +, -
* **RX or TX?** TX
* **WHICH MODE?** FM, C4FM
* **WHEN TO USE:** This option is used when using the radio to hit an repeater. Usually, repeaters needs an upper or lower TX frequency offset, so the repeater gets your signal in this different uplink frequency for spreading in the repeater main frequency.
* **CAVEAT:** The frequency shift is governed by standard values - and your 991A is aware of these frequencies and can calculate it. This is named *ARS - Automatic Repeater Shift*. If you set your radio configurations `084` and `085` to `On`, then the radio automatically calculates the proper transmit shift frequency.

## REV
* **WHAT:** Listen to **Reverse** Frequency
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** RX
* **WHICH MODE?** FM, C4FM
* **WHEN TO USE:** Use this functionality to check the repeater's uplink frequency - Use it to hear what the other party is actually transmitting to the repeater.
* **CAVEAT:** Only of use if you are using a repeater shift (+ or -). Some examples: if you can hear someone transmitting in the uplink frequency, so you can determine if the fellow chap is nearby, or check the other party modulation to the repeater, etc.

## SQL OFF
* **WHAT:** Temporarily set your squelch to zero, opening the receiving audio
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** RX
* **WHICH MODE?** All modes
* **WHEN TO USE:** Useful when you are using squelched audio. Push the button and the squelch opens and you hear the audio, without having to reprogram the squelch level.
* **CAVEAT:** Especially useful when you are receiving an mobile station or something with an variable signal - and you don't have time/want to reprogram your squelch level.

## T.CALL
* **WHAT:** Sends an 1750 Hz Tone call
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** TX
* **WHICH MODE?** FM
* **WHEN TO USE:** Some repeaters requires an 1750 tone before you transmit, in order to arm the repeater. Hit `T.CALL` so the radio can activate the remote repeater.
* **CAVEAT:** This is something more common in European continent. Do not mistake with CTSS/DCS tone, this is an entirely different animal.

## TONE/DCS
* **WHAT:** Selects the radio tone or digital encoding to be sent along your signal.
* **AVAILABLE OPTIONS:** A number of options:
    1. **Off** - No tone/code encoding or decoding
    2. **ENC** - *Transmission only* - Encodes the configured CTSS [Tone](#tone) along your transmission for proper remote squelch. Very used in FM repeaters.
    3. **CTCSS** - *Receiving only* - Only open the radio squelch if the incoming/receiving signal matches the configured CTSS [Tone](#tone) setting. Useful if you have a friend and you guys have combined an specific tone for your conversation - So when the signal matches the tone, your radio opens squelch and outputs the other party signal.
    4. **D.ENC** - *Transmission only* - Encodes the configured [DCS](#dcs) code along your transmission for proper remote squelch. Very used in FM repeaters.
    5. **DCS** - *Receiving only* - Only open the radio squelch if the incoming/receiving signal matches the configured [DCS](#dcs) code setting. Useful if you have a friend and you guys have combined an specific DCS code for your conversation - So when the signal matches the code, your radio opens squelch and outputs the other party signal.
* **RX or TX?** RX and TX
* **WHICH MODE?** FM
* **WHEN TO USE:** Explained in each option.
* **CAVEAT:** --

## MUTE
* **WHAT:** Quickly mute the receiving signal
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** RX
* **WHICH MODE?** All modes
* **WHEN TO USE:** Hit the Mute button if you find inconvenient to just reduce the main radio volume.
* **CAVEAT:** I really can't find much of use of this functionality, what to say caveats...

# Menu 8
C4FM functions

| [GM](#gm) | [AMS](#ams) | [X](#x) | [DIGITAL](#digital) |
| --- | --- | --- | --- |
| [<= BACK](#menu-7) | **[TONE](#tone)** | **[DCS](#dcs)** | [FWD =>](#menu-9) |

## GM
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** C4FM
* **WHEN TO USE:** 
* **CAVEAT:** 

## AMS
* **WHAT:** 
* **AVAILABLE OPTIONS:** 
* **RX or TX?** 
* **WHICH MODE?** C4FM
* **WHEN TO USE:** 
* **CAVEAT:** 

## X
* **WHAT:** 
* **AVAILABLE OPTIONS:** Push buttonon
* **RX or TX?** 
* **WHICH MODE?** C4FM
* **WHEN TO USE:** 
* **CAVEAT:** 

## DIGITAL
* **WHAT:** 
* **AVAILABLE OPTIONS:** 
* **RX or TX?** 
* **WHICH MODE?** C4FM
* **WHEN TO USE:** 
* **CAVEAT:** 

## TONE
* **WHAT:** Defines the CTSS tone to be encoded or decoded in function [TONE/DCS](#tonedcs)
* **AVAILABLE OPTIONS:** All standard tones, from `67.0 Hz` to `254.1 Hz`. Use with "Multi" encoder.
* **RX or TX?** RX and TX
* **WHICH MODE?** FM
* **WHEN TO USE:** This is used in conjunction with the [TONE/DCS](#tonedcs) setting, defining the CTSS tone to be encoded or the tone to be received and open squelch.
* **CAVEAT:** --

## DCS
* **WHAT:** Defines the DCS Code to be encoded or decoded in function [TONE/DCS](#tonedcs)
* **AVAILABLE OPTIONS:** DCS codes from `023` to `754`. Use with "Multi" encoder.
* **RX or TX?** RX and TX
* **WHICH MODE?** FM
* **WHEN TO USE:** Also, this setting is used in conjunction with the [TONE/DCS](#tonedcs) setting, defining the DCS code to be encoded or the code to be received and open squelch.
* **CAVEAT:** ---

# Menu 9
Record & playback pre-recorded messages

| [CH1](#ch1-5) | [CH2](#ch1-5) | [CH3](#ch1-5) | [CH4](#ch1-5) |
| --- | --- | --- | --- |
| [<= BACK](#menu-8) | **[CH5](#ch1-5)** | **[MEM](#mem)** | [FWD =>](#menu-10) |

## CH1-5
* **WHAT:** Plays an previously recorded message.
* **AVAILABLE OPTIONS:** Push Buton
* **RX or TX?** TX
* **WHICH MODE?** CW, SSB, AM
* **WHEN TO USE:** This is a useful tool to play repetitive messages, like CQ, reports, etc.
* **CAVEAT:** You will only get the feedback if you enable the [Moni](#moni) function. Also, you will only actually transmit if you have the [BK-IN](#bk-in) enabled. With BK-IN off, you will only hear the playback without transmitting (if you have enabled Moni and in a suitable volume). These playbacks are also done by the Remote Control unit FH-2. **IF** you are into the Do-It-Yourself, instead of coughing around $100 in a new one, you can build yours for less than $10 - [Check this project](https://github.com/rfrht/RFH-2).

## MEM
* **WHAT:** Records a new message for [CH 1-5](#ch1-5) buttons
* **AVAILABLE OPTIONS:** Push Button
* **RX or TX?** --
* **WHICH MODE?** CW, SSB, AM
* **WHEN TO USE:** Hit the `MEM` button and then the desired [CH 1-5](#ch1-5) button to assign a voice message to that button.
* **CAVEAT:** To start the recording, hold PTT. To end the recording, push the `MEM` button. You are limited to 20 seconds for each button.

# Menu 10
Bottom Row Configuration Menu

| [SWAP F1](#swap-f1-f4) | [SWAP F2](#swap-f1-f4) | [SWAP F3](#swap-f1-f4) | [SWAP F4](#swap-f1-f4) |
| --- | --- | --- | --- |
| [<= BACK](#menu-9) |  |  | [FWD =>](#menu-1) |

## SWAP F1-F4
* **WHAT:** Reprograms the bottom button row of your transceiver to any function you like!
* **AVAILABLE OPTIONS:** Push button
* **RX or TX?** --
* **WHICH MODE?** All Modes
* **WHEN TO USE:** *Do not miss it!* This is a handy function that will enable you to have four of your most favourite and useful functions at your reach in the bottom row of the menu! Just hit the button, the bottom row button will start flashing, find your desired function, push it and poof - it will show in the bottom line. Simple as that. A MUST.
* **CAVEAT:** Each mode (C4FM, CW, SSB, FM, AM) has its own setting for the bottom row! Be sure to customize the bottom row with the most used settings by you in each mode! For example, in FM I have [Meter](#meter), [Vox](#vox), [MCH](#mch) and [Scan](#scan). In SSB on the other hand, I have [Meter](#meter), [Ch Dial](#ch-dial), [Vox](#vox) and [DNR](#dnr).

![Yaesu FT-991A Menu Settings](https://rf3.org:8443/q/wink-menus.png)
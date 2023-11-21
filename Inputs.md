## Audio sources
<table>
<tr>
<td>
<img src="https://github.com/Megaemce/mobbler/assets/1651451/0f6e8ced-3737-4049-a7c2-c84856fa46ad.png" width="300" height="200"/>
</td>
<td>

Description:
* Play any modern audio file or choose from already provided list

Options:
* **Source list**: Loaded sounds
* **Loop**: Enables sound looping

Parameters:
* **Playback rate**: Increases the playback rate squeeze the sound wave into a smaller time window, which increases its frequency
* **Detune**: Determine how much signal will be played out of tune

Code:
* [audioSource.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/inputs/audioSource.js)

Input-output type:
* Output only

</td>
</tr>
</table>

## Live input 
<table>
<tr>
<td>
<img src="https://github.com/Megaemce/mobbler/assets/1651451/f80af267-9290-4860-b4e4-cc184727c938" height="200"/>
</td>
<td>

Description:
* Receives signal from microphone

Code:
* [liveInput.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/inputs/liveInput.js)

Input-output type:
* Output only

</td>
</tr>
</table>

## Offset
<table>
<tr>
<td>
<img src="https://github.com/Megaemce/mobbler/assets/1651451/733134a5-a880-4114-a31c-5d2a9c7ba449.png" height="200"/>
</td>
<td>

Description:
* Outputs a constant, unchanging signal at given amplitude

Parameters:
* **Offset**: Amplitude of single unchanging value

Code:
* [offset.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/inputs/offset.js)

Input-output type:
* Output only

</td>
</tr>
</table>

## Oscillator
<table>
<tr>
<td>
<img src="https://github.com/Megaemce/mobbler/assets/1651451/71aa7668-ecaf-478d-8d79-17a76a48c4bd.png" height="200"/>
</td>
<td>

Description:
* Outputs a periodic waveform, such as a sine wave, square, sawtooth or triangle at various frequency

Options:
* **Waves list**: Types of periodic wave

Parameters:
* **Frequency**: Number of complete cycles a waveform makes in a second
* **Detune**: Determine how much signal will be played out of tune
* **Amplitude**: Max amplitude of the oscillator signal

Code:
* [oscillator.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/inputs/oscillator.js)

Input-output type:
* Output only

</td>
</tr>
</table>

## Pulse oscillator
<table>
<tr>
<td>

<img src="https://github.com/Megaemce/mobbler/assets/1651451/a17b85c8-3827-4a9f-982c-921b2cfe398f.png" height="200"/>
</td>
<td>

Description:
* Outputs a square waveform with [asymmetric mark-space ratio](https://user-images.githubusercontent.com/1651451/146574582-e7d6bca3-3e90-49f0-96d0-92296b2e150a.png)

Parameters:
* **Frequency**: Number of complete cycles a waveform makes in a second
* **Detune**: Determine how much signal will be played out of tune
* **Width**: The amount of time the oscillator spends in the high and low part of its cycle
* **Amplitude**: Max amplitude of the oscillator signal

Code:
* [pulseOscillator.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/inputs/pulseOscillator.js)

Input-output type:
* Output only

</td>
</tr>
</table>
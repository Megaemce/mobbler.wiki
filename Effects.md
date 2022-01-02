## Test
<table>
<tr><th>Parameters</th><th>Other details</th><tr>
<tr><td>

**Speed**
> Frequency of oscillator that change bandpass inital frequency

**Q**
> Controls the width of the band. The width becomes narrower as the Q value increases

**Depth**
> Depth of the bandpass change from oscillator

</td><td valign="top">

I/O type:
* Input & Output

Code: 
* [wahwah.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/wahwah.js)

</td><tr>
</table>

![image](https://user-images.githubusercontent.com/1651451/147883571-9209fa5c-5687-44c8-98a9-3ba0cfb57d04.png)


## Chorus 
Description:
* Creates a multiple copies of a signal, varying its pitch and then mixing the modulated copies with the original signal

Input-output type:
* Input & Output

Parameters:
* **Delay time**: Number of seconds from input signal to be storage and play back
* **Depth**: Length of the effect
* **Feedback**: The return of a portion of the output signal back into delay loop
* **Speed**: Frequency of oscillator that makes change in delay time

Code:
* [chorus.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/chorus.js)

![image](https://user-images.githubusercontent.com/1651451/147491754-f1418b0b-1972-4c93-b3c1-d67375c794ca.png)

## Delay effect
Description:
* Multi-node effects in which an audio signal is recorded, reproduced at a time delay, then mixed with the original (main different from "Delay" module), non-delayed signal to create a variety of effects

Input-output type:
* Input & Output

Parameters:
* **Wetness**: Loudness of signal with full amount of an effect
* **Delay time**: Number of seconds from input signal to be storage and play back
* **Feedback**: The return of a portion of the output signal back into delay loop

Code:
* [delayEffect.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/delayEffect.js)


![image](https://user-images.githubusercontent.com/1651451/147883571-9209fa5c-5687-44c8-98a9-3ba0cfb57d04.png)

## Distortion
Description:
* Multi-node effects in which waveform is deformed (clipped) creating a distorted or "dirty" signal

Input-output type:
* Input & Output

Options:
* **Clipping type**: Type of <a href="https://www.sweetwater.com/insync/boost-overdrive-distortion-fuzz-pedals-whats-the-difference/">clipping</a>

Parameters:
* **Gain**: Multiplication of sound volume
* **Precut**: Pre-distortion bandpass filter frequency
* **Drive**: Overdrive amount. Only in soft clipping
* **Postcut**: Post-distortion lowpass filter cutoff frequency

Code:
* [distortion.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/distortion.js)

![image](https://user-images.githubusercontent.com/1651451/147883555-fd3601ac-1ef4-41f6-a08e-4abe38f08715.png)


## Flanger
Description:
* Blends the signal with a copy of that signal at a slight time delay, then modifying the delayed copy, creating a "swirling" sound

Input-output type:
* Input & Output

Parameters:
* **Delay time**: Number of seconds from input signal to be storage and play back
* **Depth**: Length of the effect
* **Feedback**: The return of a portion of the output signal back into delay loop
* **Speed**: Frequency of oscillator that makes swirling sounds

Code:
* [flanger.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/flanger.js)

![image](https://user-images.githubusercontent.com/1651451/147883587-a4e773f9-f1e6-48f5-a6be-27fb050d51b9.png)

## Reverb
Description:
* Creates persistence of sound after the sound is produced

Input-output type:
* Input & Output

Options:
* **IR list**: Different types of preloaded <a href="https://en.wikipedia.org/wiki/Impulse_response">IR</a>

Parameters:
* **Dryness**: Loudness of signal without any signal processing
* **Wetness**: Loudness of signal with full amount of an effect

Code:
* [reverb.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/reverb.js)

![image](https://user-images.githubusercontent.com/1651451/147883608-fbd1898a-2e70-4641-89bd-e74205847ab1.png)

## Tremolo (Gain)
Description:
* Makes a rapid shift in amplitue thus creating "shaking" musical effect

Input-output type:
* Input & Output

Parameters:
* **Speed**: Frequency of oscillator that makes trembling effect

Code:
* [gainTremolo.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/gainTremolo.js)

![image](https://user-images.githubusercontent.com/1651451/147883622-b547b665-be26-43ad-aa27-a45b7a9e3f5e.png)

## Tremolo (Panner)
Description:
* Makes a rapid shift in pan thus creating "shaking" musical effect sliding from left to right channel

Input-output type:
* Input & Output

Parameters:
* **Speed**: Frequency of oscillator that makes trembling effect

Code:
* [pannerTremolo.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/pannerTremolo.js)

![image](https://user-images.githubusercontent.com/1651451/147883633-325871bd-0d62-404d-ac37-cd18809f73e3.png)

## Vibrato
Description:
* Regular, pulsating change of pitch

Input-output type:
* Input & Output

Parameters:
* **Width**: Width of the sine wave used in vibrato. More make the sound more distorted
* **Speed**: Frequency of oscillator that makes change in simulated periodic variations of pitch

Code:
* [vibrato.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/vibrato.js)

![image](https://user-images.githubusercontent.com/1651451/147878921-2b3de19a-ef31-434b-b7e8-8854720a7f35.png)

## WahWah
Description:
* Altering the resonance of musical notes to extend expressiveness, sounding much like a human voice saying the syllable wah

Input-output type:
* Input & Output

Parameters:
* **Speed**: Frequency of oscillator that change bandpass inital frequency
* **Q**: Controls the width of the band. The width becomes narrower as the Q value increases
* **Depth**: Depth of the bandpass change from oscillator

Code:
* [wahwah.js](https://github.com/Megaemce/mobbler/blob/main/js/modules/effects/wahwah.js)

![image](https://user-images.githubusercontent.com/1651451/147878990-8678781b-12ef-45bb-94f3-0022bd84f9ff.png)

## Biquad filter
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/142767534-9a52983d-065b-4eca-bd62-781bf866b7a5.png"/>
</td>
<td>
Description:
<ul>
<li>Second order <a href="https://en.wikipedia.org/wiki/Infinite_impulse_response">IIR</a> filter. It is high enough order to be useful on its own, and   - because of coefficient sensitivities in higher order filters   - the biquad is often used as the basic building block for more complex filters</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Options:
<ul>
<li><b>Type list</b>: Filtering algorithm the node is implementing</li>
</ul>
As every parameter got different meaning depand on filtering algorithm type check parameters' hint in live version for better description.<br>
Parameters:
<ul>
<li><b>Frequency</b></li>
<li><b>Detune</b></li>
<li><b>Q</b></li>
<li><b>Gain</b></li>
</ul>
</td>
</tr>
</table>

## Convoler
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/142767558-ccfc8341-2361-49e8-85f0-3f98ca81feb0.png"/>
</td>
<td>
Description:
<ul>
<li>Takes the sonic properties of a real world object (acoustic space, analogue gear etc) and applys those to a given signal to mimic the sound of the original device/space</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Options:
<ul>
<li><b>IR list</b>: Different types of preloaded <a href="https://en.wikipedia.org/wiki/Impulse_response">IR</a></li>
<li><b>Normalizer</b>: Apply a fixed amount of gain to audio so that the highest peak is set at the highest acceptable recording level</li>
</ul>
</td>
</tr>
</table> 

## Crossfade

<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/147878697-97e49d03-809e-42e4-9fc1-d5e8388306fa.png"/>
</td>
<td>
Description:
<ul>
<li>Makes smooth transition between the two inputs. If more inputs will be added first one will be dropped and replaced by second. The new input will become second track.</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b>Ratio:</b> Crossfade ratio between input one and two. 0 is full first, 100 is full second</li>
</ul>
</td>
</tr>
</table>

## Delay
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/142767616-34e2f003-697e-470e-ae95-60ef1e7b3a8f.png"/>
</td>
<td>
Description:
<ul>
<li>Records audio signal and then reproduces at a time delay</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b>Delay time</b>: Number of seconds by which the signal will be delayed</li>
</ul>
</td>
</tr>
</table>


## Dynamics compressor
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/142767638-1086e53a-d271-4d82-acfd-0f5d859a6cf6.png"/>
</td>
<td>
Description:
<ul>
<li>Reduces the volume of loud sounds or amplifies quiet sounds, thus reducing or compressing an audio signal's <a href="https://en.wikipedia.org/wiki/Dynamic_range">dynamic range</a></li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b>Threshold</b>: The level at which a dynamics processing unit will begin to change the gain of the incoming signal</li>
<li><b>Knee</b>: Determines how abruptly or gradually compression begins once the sound level crosses the threshold</li>
<li><b>Ratio</b>: The amount of gain reduction. Input level over this amount dB will be reduced by 1dB over the threshold</li>
<li><b>Attack</b>: The point where the sound begins and increases in volume to its peak</li>
<li><b>Release</b>: The rate at which the volume drops to zero as the sound stops playing</li>
</ul>
</td>
</tr>
</table>

## Envelope
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/146603116-d53e6bc4-f66c-4ba4-a367-36b90c098ea8.png"/>
</td>
<td>
Description:
<ul>
<li>Describes how a sound changes over time. When connected to parameter it works like a looper</li>
</ul>
Input-output type:
<ul>
<li>Output (parameter only)</li>
</ul>
Parameters:
<ul>
<li><b>Delay</b>: Number of second by which envelope start will be delayed</li>
<li><b>Attack</b>: Time taken for initial run-up of level from nil to peak, beginning when the key is pressed</li>
<li><b>Decay</b>: Time taken for the subsequent run down from the attack level to the designated sustain level</li>
<li><b>Sustain</b>: Level during the main sequence of the sound's duration, until the key is released</li>
<li><b>Hold</b>: Number of second by which sound will be played on the sustain level</li>
<li><b>Release</b>: Time taken for the level to decay from the sustain level to zero after the key is released</li>
</ul>
</td>
</tr>
</table>

## Equalizer
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/147878811-241c932a-9d26-4edb-9a53-fe3da737b70d.png"/>
</td>
<td>
Description:
<ul>
<li>Adjusting the volume of different frequency bands within an audio signal</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b><i>XXX</i>HZ</b>: Boost or an attenuation of frequency XXXHz</li>
<li><b>Band width</b>: Controls the width of the frequency band. The greater the value, the larger the frequency band</li>
</ul>
</td>
</tr>
</table>

## Gain
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/142767762-d60a5f4b-9538-4c5e-8963-f6f1b3f09d8b.png"/>
</td>
<td>
Description:
<ul>
<li>Increases audio signal strength</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b>Gain</b>: Multiplication of sound volume</li>
</ul>
</td>
</tr>
</table>

## Stereo panner
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/1651451/143776951-544685f7-dc2b-4e71-901d-030515d9e5a4.png"/>
</td>
<td>
Description:
<ul>
<li>Pans an audio stream left or right</li>
</ul>
Input-output type:
<ul>
<li>Input & Output</li>
</ul>
Parameters:
<ul>
<li><b>Pan</b>: Amount of panning to apply. Full left pan is -1 and full right pan is 1
</li>
</ul>
</td>
</tr>
</table>
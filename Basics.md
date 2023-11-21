## Biquad filter
Second order <a href="https://en.wikipedia.org/wiki/Infinite_impulse_response">IIR</a> filter. It is high enough order to be useful on its own, and - because of coefficient sensitivities in higher order filters - the biquad is often used as the basic building block for more complex filters

Input-output type:
* Input & Output

Options:
* **Type list**: Filtering algorithm the node is implementing

> [!NOTE] 
> Since each parameter has a different meaning, depending on the type of filtering algorithm, please check the parameter hint in the live version for a better description.

Parameters:
* **Frequency**
* **Detune**
* **Q**
* **Gain**

<img src="https://user-images.githubusercontent.com/1651451/142767534-9a52983d-065b-4eca-bd62-781bf866b7a5.png"/>

## Convoler
Takes the sonic properties of a real-world object (acoustic space, analog equipment, etc.) and applies them to a given signal to mimic the sound of the original device/space

Input-output type:
* Input & Output

Options:
* **IR list**: Different types of preloaded <a href="https://en.wikipedia.org/wiki/Impulse_response">IR</a>
* **Normalizer**: Apply a fixed amount of gain to audio so that the highest peak is set at the highest acceptable recording level

<img src="https://user-images.githubusercontent.com/1651451/142767558-ccfc8341-2361-49e8-85f0-3f98ca81feb0.png"/>


## Crossfade
Makes smooth transition between the two inputs. If more inputs will be added first one will be dropped and replaced by second. The new input will become second track.

Input-output type:
* Input & Output

Parameters:
* **Ratio:** Crossfade ratio between input one and two. 0 is full first, 100 is full second

<img src="https://user-images.githubusercontent.com/1651451/147878697-97e49d03-809e-42e4-9fc1-d5e8388306fa.png"/>


## Delay
Records audio signal and then reproduces at a time delay

Input-output type:
* Input & Output

Parameters:
* **Delay time**: Number of seconds by which the signal will be delayed

<img src="https://user-images.githubusercontent.com/1651451/142767616-34e2f003-697e-470e-ae95-60ef1e7b3a8f.png"/>


## Dynamics compressor
Reduces the volume of loud sounds or amplifies quiet sounds, thus reducing or compressing an audio signal's <a href="https://en.wikipedia.org/wiki/Dynamic_range">dynamic range</a>

Input-output type:
* Input & Output

Parameters:
* **Threshold**: The level at which a dynamics processing unit will begin to change the gain of the incoming signal
* **Knee**: Determines how abruptly or gradually compression begins once the sound level crosses the threshold
* **Ratio**: The amount of gain reduction. Input level over this amount dB will be reduced by 1dB over the threshold
* **Attack**: The point where the sound begins and increases in volume to its peak
* **Release**: The rate at which the volume drops to zero as the sound stops playing

<img src="https://user-images.githubusercontent.com/1651451/142767638-1086e53a-d271-4d82-acfd-0f5d859a6cf6.png"/>

## Envelope
Describes how sound changes over time. When connected to a parameter, it works like a looper

Input-output type:
* Output (parameter only)

Parameters:
* **Delay**: Number of second by which envelope start will be delayed
* **Attack**: Time taken for initial run-up of level from nil to peak, beginning when the key is pressed
* **Decay**: Time taken for the subsequent run down from the attack level to the designated sustain level
* **Sustain**: Level during the main sequence of the sound's duration, until the key is released
* **Hold**: Number of second by which sound will be played on the sustain level
* **Release**: Time taken for the level to decay from the sustain level to zero after the key is released

<img src="https://user-images.githubusercontent.com/1651451/146603116-d53e6bc4-f66c-4ba4-a367-36b90c098ea8.png"/>


## Equalizer
Adjusting the volume of different frequency bands within an audio signal

Input-output type:
* Input & Output

Parameters:
* ***XXX*****HZ**: Boost or an attenuation of frequency XXXHz
* **Band width**: Controls the width of the frequency band. The greater the value, the larger the frequency band

<img src="https://user-images.githubusercontent.com/1651451/147878811-241c932a-9d26-4edb-9a53-fe3da737b70d.png"/>

## Gain
Increases audio signal strength

Input-output type:
* Input & Output

Parameters:
* **Gain**: Multiplication of sound volume

<img src="https://user-images.githubusercontent.com/1651451/142767762-d60a5f4b-9538-4c5e-8963-f6f1b3f09d8b.png"/>


## Stereo panner
Pans an audio stream left or right

Input-output type:
* Input & Output

Parameters:
* **Pan**: Amount of panning to apply. Full left pan is -1 and full right pan is 1

<img src="https://user-images.githubusercontent.com/1651451/143776951-544685f7-dc2b-4e71-901d-030515d9e5a4.png"/>

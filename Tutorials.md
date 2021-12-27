Learn how to recreate some of the modules available in [Effects](https://github.com/Megaemce/mobbler/wiki/Effects) menu. 

## Recreating [Tremolo (Gain)](https://github.com/Megaemce/mobbler/wiki/Effects#tremolo-gain) effect
Level: ★☆☆☆☆

> To complete this task you will need to know:<br><ul><li>[How to rename module](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-modules)</li><li>[How to rename parameter](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-parameters)</li></ul>

Instruction:
1. Create `Gain` module and rename it to `Input & Output`
2. Create `Oscillator` module
   - Leave `sine` type
   - Change `Frequency` value to `3 Hz` 
   - Change `Oscillator`'s frequency name to `Speed`
3. Connect `Oscillator` with `Input`'s gain parameter
4. _Tremolo_ module with all its parameters is ready!

![image](https://user-images.githubusercontent.com/1651451/143019613-c82a6b50-402e-47a7-85ce-45bf996db83e.png)

## Recreating [Reverb](https://github.com/Megaemce/mobbler/wiki/Effects#reverb) effect
Level: ★★☆☆☆

> To complete this task you will need to know:<br><ul><li>[How to rename module](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-modules)</li><li>[How to rename parameter](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-parameters)</li></ul>

Instruction:
1. Create four `Gain` modules
   - Rename first `Gain` module to `Input`
   - Rename second `Gain` module to `Output`
   - Rename third `Gain` module to `Wetness`
     - Change `Wetness`'s gain name to `Wetness`
   - Rename fourth `Gain` module to `Dryness`
     - Change `Dryness`'s gain name to `Dryness`
2. Create one `Convoler` module
3. Connect them as follows:
   - `Input` with `Convoler`
   - `Input` with `Dryness`
   - `Convoler` into `Wetness`
   - `Wetness` with `Output`
   - `Dryness` with `Output`
4. _Reverb_ module with all its parameters is ready!

![image](https://user-images.githubusercontent.com/1651451/143022572-0ac5ac25-2fca-46f8-bffa-41c39a4d9e84.png)

## Recreating [Delay effect](https://github.com/Megaemce/mobbler/wiki/Effects#delay-effect)
Level: ★★★☆☆

> To complete this task you will need to know:<br><ul><li>[How to rename module](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-modules)</li><li>[How to rename parameter](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-parameters)</li><li>[How to open parameter's debug option](https://github.com/Megaemce/mobbler/wiki/Modules#opening-parameters-console)</li></ul>

Instruction:
1. Create four `Gain` modules
   - Rename first `Gain` module to `Input`
   - Rename second `Gain` module to `Output`
   - Rename third `Gain` module to `Wetness`
     - Change `Wetness`'s gain name to `Wetness`
   - Rename fourth `Gain` module to `Duration`
     - Change `Duration`'s gain name to `Duration`
       - Open debug option for `Duration` slider
         - Change `Max` to `1`
2. Create one `Delay` module
3. Connect them them as follows:
   - `Input` with `Wetness`
   - `Wetness` with `Output`
   - `Input` with `Delay`
   - `Delay` with `Duration`
   - `Duration` with `Delay` (create a loop)
   - `Delay` with `Output`
4. _Delay effect_ module with all its parameters is ready!

![image](https://user-images.githubusercontent.com/1651451/143023515-4f780eaa-36ed-47df-93e3-d6db6ad3a218.png)

## Recreating [Flanger](https://github.com/Megaemce/mobbler/wiki/Effects#flanger) effect
Level: ★★★★☆

> To complete this task you will need to know:<br><ul><li>[How to rename module](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-modules)</li><li>[How to rename parameter](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-parameters)</li><li>[How to open parameter's debug option](https://github.com/Megaemce/mobbler/wiki/Modules#opening-parameters-console)</li></ul>

Instruction:
1. Create four `Gain` modules
   - Rename first `Gain` module to `Input`
   - Rename second `Gain` module to `Output`
   - Rename third `Gain` module to `Feedback`
     - Rename `Feedback`'s gain name to `Feedback`
       - Open debug option for `Feedback` slider
         - Change `Max` to `1`
         - Change `Current` to `0.5` 
   - Rename fourth `Gain` module to `Depth`
     - Rename `Depth`'s gain name to `Depth`
       - Open debug option for `Depth` slider 
         - Change `Max` to `0.01`
         - Change `Step` to `0.0001` (you can even put here value like `0.0000001` to see more precisely how oscillator controls delay time)
         - Change `Current` to `0.002`
2. Create one `Delay` module
   - Open debug option for delay time slider 
     - Change `Max` to `0.01`
     - Change `Step` to `0.001`
     - Change `Current` to `0.005`
4. Create one `Oscillator` module
   - Leave `sine` type
   - Rename `Oscillator`'s frequency name to `Speed` 
     - Open debug option for `Speed` slider
       - Change `Max` to `1`
       - Change `Current` to `0.25`
5. Connect them as follows:
   - `Oscillator` with `Depth`
   - `Depth` with `Delay`'s `Delay time` parameter
   - `Input` with `Output`
   - `Input` with `Delay`
   - `Delay` with `Output`
   - `Delay` with `Feedback`
   - `Feedback` with `Input`
6. Start the `Oscillator`
7. _Flanger_ module with all its parameters is ready!

![image](https://user-images.githubusercontent.com/1651451/143058249-d9692e63-95f2-4809-828d-753bd962a8b1.png)

## Recreating [Chorus](https://github.com/Megaemce/mobbler/wiki/Effects#chorus) effect
Level: ★★★★★
> To complete this task you will need to know:<br><ul><li>[How to rename module](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-modules)</li><li>[How to rename parameter](https://github.com/Megaemce/mobbler/wiki/Modules#renaming-parameters)</li><li>[How to open parameter's debug option](https://github.com/Megaemce/mobbler/wiki/Modules#opening-parameters-console)</li></ul>
1. Create seven `Gain` modules
   - Rename first `Gain` module to `Input`
   - Rename second `Gain` module to `Output`
   - Rename third `Gain` module to `Feedback`
     - Rename `Feedback`'s gain name to `Feedback`
       - Open debug option for `Feedback` slider
         - Change `Max` to `1`
         - Change `Current` to `0.6` 
   - Rename fourth `Gain` module to `Depth L`
     - Rename `Depth L`'s gain name to `Depth L`
       - Open debug option for `Depth L` slider 
         - Change `Max` to `1`
         - Change `Current` to `0.4`
   - Rename fifth `Gain` module to `Depth R`
     - Rename `Depth R`'s gain name to `Depth R`
       - Open debug option for `Depth R` slider 
         - Change `Max` to `1`
         - Change `Min` to `-1`
         - Change `Current` to `-0.4`
   - Rename sixth `Gain` module to `Wetness`
     - Rename `Wetness`'s gain name to `Wetness`
   - Rename fifth `Gain` module to `Dryness`
     - Rename `Dryness`'s gain name to `Dryness`
2. Create two `Delay` modules
   - Rename first `Delay` module to `Delay L`
     - Set the value to `0.5`
   - Rename second `Delay` module to `Delay R`
     - Set the value to `0.5`
3. Create two `Oscillator` modules
   - Rename first `Oscillator` module to `Speed L`
     - Rename `Speed L`'s frequency name to `Speed L`
       - Set the value to `0.1`
   - Rename second `Oscillator` module to `Speed R`
     - Rename `Speed R`'s frequency name to `Speed R`
       - Set the value to `0.1`
4. Connect them them as follows:
   - `Input` with `Feedback`
   - `Feedback` with `Delay R`
   - `Feedback` with `Delay L`
   - `Delay L` with `Wetness`
   - `Delay R` with `Wetness`
   - `Wetness` with `Output`
   - `Output` with `Feedback` (create a loop)
   - `Speed L` with `Depth L`
   - `Depth L` with `Delay L`'s delay time parameter
   - `Speed R` with `Depth R`
   - `Depth R` with `Delay R`'s delay time parameter
   - `Input` with `Dryness`
   - `Dryness` with `Output`
5. Start both `Speed` modules
6. _Chorus_ module with all its parameters is ready!

![image](https://user-images.githubusercontent.com/1651451/147488700-29f0ab4f-c249-4d78-94b5-ad2e359e6686.png)

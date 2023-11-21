Module is a single audio node with/without parameters. 

Most of modules are input-output enabled thus could be used in a middle connection between other modules. 
However there are also input-only and output-only modules as well.


| Input-only module| Input-output module | Output-only module |
| :----: | :----: | :----: |
| <img src="https://github.com/Megaemce/mobbler/assets/1651451/f7177c6d-2d17-4935-9deb-c38c90efa312.png" width="135px"/> | <img src="https://github.com/Megaemce/mobbler/assets/1651451/cde51017-304b-4eaf-8d50-2185b6770716.png" width="270px"/> | <img src="https://github.com/Megaemce/mobbler/assets/1651451/fb4efef5-fe8f-4719-bf7b-1d0452a79e04.png" width="300px">|
| "_Output_" module with audio input (on the top left) and without any output cable nor parameters' input | "_Delay Effect_" module with audio input, output cable (on the right) and three parameter's inputs (_wetness_, _delay time_ and _feedback_ in the bottom) | "_Oscillator_" module without audio input and with output cable and two parameter's input (_frequency_ and _detune_) |

## Basic connection
The most basic connection is between input and output modules

<img src="https://github.com/Megaemce/mobbler/assets/1651451/05136993-9647-43e3-bfdf-71249e3d6a36.png" width="500"/>

Audio source connected with Output will play any sound directly to your speakers. 


## Categories
Modules are divided into four categories:
* [Inputs](https://github.com/Megaemce/mobbler/wiki/Inputs)
* [Basics](https://github.com/Megaemce/mobbler/wiki/Basics)
* [Effects](https://github.com/Megaemce/mobbler/wiki/Effects)
* [Outputs](https://github.com/Megaemce/mobbler/wiki/Outputs)

# Editing
Some attributes of modules can be modified by the user

## Renaming modules

1. Hover mouse over module title for 1.5s
2. When the cursor will change you can start typing
3. Save the name just by moving the mouse away from the title 

![Renaming module](https://github.com/Megaemce/mobbler/blob/main/img/renamingModule.gif)

## Renaming parameters

1. Hover mouse over parameter name for 1.5s
2. When the cursor will change you can start typing
3. Save the name just by moving the mouse away  from the parameter name

![Renaming parameter](https://github.com/Megaemce/mobbler/blob/main/img/renamingParameter.gif)

# Debug console
If you are willing to control modules even more you can open debug console which allows you to modify all of its parameter's settings

## Opening parameter's console

1. Go to the paramater that you want to edit
2. Hover mouse over slider *value* for 1s
3. Parameter's console will open right below the slider 
4. You can collapse the console by clicking on the hide button (<img src="https://github.com/Megaemce/mobbler/blob/main/img/hide.svg" height="14px">)

![Opening parameter's console](https://github.com/Megaemce/mobbler/blob/main/img/openingDebug.gif)
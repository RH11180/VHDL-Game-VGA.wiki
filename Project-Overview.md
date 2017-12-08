# Project Overview
## Introduction
In this project, we will design a game. The game character needs to avoid obstacle and gets as much time as it can. The game character will stay in place. Obstacle automatically move to the left, in order to achieve the effect of moving. What players have to do is use their own voice control game characters jump to avoid obstacles.
## Design
### Top level diagram:
![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/top%20level%20block%20diagram%20.png)
The whole project can be divided into four sections: audio input, game logic & image generation, LCD display and VGA output.
### Section Diagram:
    The audio input design applies the concept of sound sampling.
Example of Sound sampling diagram:

![](http://manual.audacityteam.org/o/m/images/e/e2/waveform_digital.png)

    The block diagram of WM8731 is also important to understand how the Audio CODEC function.
Block diagram of WM8731：![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/wm8731.PNG)
    
The input and output ports supply the clock inputs connecting the Audio CODEC. The AUDIO CODEC system sample the sound input from microphone and then send to the AUDIO CODEC interface system and then the circuit will receive data from system and function.
    Microphone input is a high impedance, low capacitance input which we use in our design. The Microphone input includes a programmable volume adjustments and a mute function, allowing a matched interface to ADC and also preventing high frequency aliasing into audio band. Below is the Schematic of Microphone input

![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/mic.PNG)
  
LCD Display Diagram:

![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/LCD%20block%20diagram.png)

  VGA Output Diagram:

![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/vga_block_diagram.jpg)

## Contributions 
### [Haixu Dong](https://github.com/RH11180/VHDL-Game-VGA/wiki/Contributions-Haixu-Dong)
### [Runqiu Hu](https://github.com/RH11180/VHDL-Game-VGA/wiki/Contributions-Runqiu-Hu)
## Known Issues
Unable to solve how the DE2 115 mic in function resulting in failure of audio input part. Possible solution is reference existing code(both VHDL and Verilog) online and try to understand their project first and then make modification.
## Intellectual Property
Game logic and image generation are original code. The start and end of it are marked in the [code](https://github.com/RH11180/VHDL-Game-VGA/blob/master/vhdl_game_vga.vhd).  

## Conclusion
We can not complete all of the original idea becasue the audio signals can not be correctly input to DE2-115. In this case, we use key3 on the DE2-115 board to be the control of the character. The rest of the program is working fine. Another deficiency is the image, whether it is character or obstacle we can only be displayed in the form of a square.
For more details, please download demo video: [Demo video](https://github.com/RH11180/VHDL-Game-VGA/blob/master/Demo.MOV)
## Reference
The VGA control code and LCD control was used from https://eewiki.net. 

LCD Module Controller: https://eewiki.net/pages/viewpage.action?pageId=4096079

VGA Controller: https://eewiki.net/pages/viewpage.action?pageId=15925278

Audio CODEC datasheet: http://www.johnloomis.org/altera/DE2/Datasheets/Audio%20CODEC/WM8731_WM8731L.pdf

Audio system, experiment link, Laboratory Exercise 12:ftp://ftp.altera.com/up/pub/Intel_Material/Laboratory_Exercises/Digital_Logic/VHDL/lab12.pdf

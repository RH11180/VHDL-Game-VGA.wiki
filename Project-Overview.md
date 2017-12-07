# Project Overview
## Introduction
In this project, we will design a game. The game character needs to avoid obstacle and gets as much time as it can. The game character will stay in place. Obstacle automatically move to the left, in order to achieve the effect of moving. What players have to do is use their own voice control game characters jump to avoid obstacles.
## Design
The whole project can be divided into four parts: audio input, game logic & image generation, LCD display and VGA output.
![](https://github.com/RH11180/VHDL-Game-VGA/blob/master/top%20level%20block%20diagram.png)
  
## Contributions 
Haixu Dong: responseable for the audio input part. Converting sound input(which is an analog signal) into digital signal. This part can be done with the equipped AUDIO CODEC on DE2 115 board and can sampling 48000 sound sample per second. Figuring out how the Audio CODEC work, using the mic in port on board as input and change that to an either 1 or 0 input.
## Known Issues
## Intellectual Property
## Conclusion
Having practice on the application on portable microphone on DE2 115 board. Learning the idea of a low power kind of stereo CODEC WM8731
## Reference
Audio CODEC datasheet: http://www.johnloomis.org/altera/DE2/Datasheets/Audio%20CODEC/WM8731_WM8731L.pdf

## November 12, 2026 - 3.2 hours
### Doing research about custom keyboard

So this was my first time designing a Keyboard . So I went online and research a bit about how to make a custom keyboard and I got to know that It is very much similar ot that of a micropad , it's just in a bit bigger format with more switchs. So for this keyboard I choosed 60% layout because it has all the nessery keys also has a compact design. Over to that I choosed Raspberry Pico as the main microcontroller for this project. And if possible I will try to intrigate per switch leds SK series Leds as well and a small Oled Screen on the side. 
More or So like this ![image.png](https://cdn.hackclub.com/01a1d19b-8a09-7b10-8e9a-bc075b467b96/image.png)

## November 13, 2026 - 2.5 hour
### Finilizing components and it's footprints/Symbols
So for the keyboard we will need switches , To bo specific HotSwapable switches . I checked the kicad library and there wasn't any specific Footprint/Symbools for it So I downloaded it from the web, after that We would need diodeds which will be simple through hole, and For the screen we will go for 3.5 inch LCD screen ![image.png](https://cdn.hackclub.com/01a1d384-6b87-781e-b804-2d8273116a38/image.png) next comes the MCU so for that we will be using Raspberry Pico . I will try to make the Keyboard as compcat as possible . NO LEDs for this built as it will overcomplex the routing for me. Ya that is it . Now wew ill move to make the schematics for the keyboard.

## November 13, 2026 - 0.67 hours
### Few design changes

So there are going to be a few design changes up onto this ptoject regarding the keyboard size. So to make it more compcact we are going to use a custom chip as MCU , something like this ![image.png](https://cdn.hackclub.com/01a1d3a1-9941-7a57-ab8c-875a67d02618/image.png)as it saves space and I am thinging of shifting to a compact 60% layout design ass well. Also the diodes that we are going to use will also be smd components. 

## November 13, 2026 - 5.4 hour
### Made the Keyboard Matrix

So I started making the keyboard key matrix. So I added an diode to each switch for ghosting protection. then I started specifitying the swtiches as per the layout and made changes to there footprint size where required. I also added stabalizers for switches over 2U . then one by one I arranged the switch in the  matrix after that I rechecked it and made neccery changes andd this is how it looks at the end ![Screenshot_2026-11-13_121449.png](https://cdn.hackclub.com/01a1d3ab-1ebd-7a6a-9795-9cff98b55e5b/Screenshot_2026-11-13_121449.png) after that I routed the rows and the columns and added labels to it ![Screenshot_2026-11-13_121259.png](https://cdn.hackclub.com/01a1d3ab-c2bd-74b6-aabc-0d2f40b1a14e/Screenshot_2026-11-13_121259.png)

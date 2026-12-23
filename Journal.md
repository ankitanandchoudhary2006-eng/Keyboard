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

## November 14, 2026 - 5.4 hour
### Made the Keyboard Matrix

So I started making the keyboard key matrix. So I added an diode to each switch for ghosting protection. then I started specifitying the swtiches as per the layout and made changes to there footprint size where required. I also added stabalizers for switches over 2U . then one by one I arranged the switch in the  matrix after that I rechecked it and made neccery changes andd this is how it looks at the end ![Screenshot_2026-11-13_121449.png](https://cdn.hackclub.com/01a1d3ab-1ebd-7a6a-9795-9cff98b55e5b/Screenshot_2026-11-13_121449.png) after that I routed the rows and the columns and added labels to it ![Screenshot_2026-11-13_121259.png](https://cdn.hackclub.com/01a1d3ab-c2bd-74b6-aabc-0d2f40b1a14e/Screenshot_2026-11-13_121259.png)

## November 15, 2026 - 5.8 hours
### Making the MCU circuit and other connections

So first I made the symbol for the switch matrix so that I could intrigate it to main MCU schematics  then made added labels onnto it ![image.png](https://cdn.hackclub.com/01a1d6d3-a267-7437-b09d-ac2454d41206/image.png) then I started with making the MCU circuit first I added USb-C symbol and made it's circuit ![image.png](https://cdn.hackclub.com/01a1d6d7-1a2a-7786-946c-0491c6e9715b/image.png) then I added the voltage regulator and ESD protection circuit. after that I made the sereial convertor circuit and the Boot/Reset circuit ![image.png](https://cdn.hackclub.com/01a1d6da-4790-7af0-b419-32427a180e4e/image.png) then I added the STM32F072CBT6 MCU and made it's circuit and made all the label and decoupling capacitors and this is the final look ![image.png](https://cdn.hackclub.com/01a1d6db-784c-7a87-ac37-c28d40ddd8f6/image.png)

##  November 16, 2026   - 5.2 hours
### Making the PCB layout for keyboard 

SO first I arranged all the switches as per there specified layout and then I added the stabalizers for the switches over 2U then I placed the diodes near each of the switches to which they are connected after that To make space for USB-C I rotated 2 of the first rows switches to make space for the USB-C connection . The PCb looks like this now ![Screenshot_2026-11-14_033202.png](https://cdn.hackclub.com/01a1d6fb-029d-7c3f-821d-c17ee4895bf1/Screenshot_2026-11-14_033202.png) then I make the layout for the USB-C circuit , STM32 circuit and voltage regulator ![Screenshot_2026-11-14_033252.png](https://cdn.hackclub.com/01a1d6ff-de52-7b7d-9f40-559deea19a1b/Screenshot_2026-11-14_033252.png) then I intregated that onto the PCB and made few changes on layout after that I made the bounder for the keyboard and this is how it looks ![image.png](https://cdn.hackclub.com/01a1d701-17d8-7fdf-b7d0-c32f8ad98dc5/image.png)![Screenshot_2026-11-14_033720.png](https://cdn.hackclub.com/01a1d701-6086-74f5-9505-aef4f48b0e3f/Screenshot_2026-11-14_033720.png)


##   November 16, 2026   - 4.1 hour
### Routing the PCB 

So I started routing the PCB . First I routed all the diodes to the switch then ![Screenshot_2026-11-14_040753.png](https://cdn.hackclub.com/01a1d71e-409d-73b0-ae6b-6802b895417a/Screenshot_2026-11-14_040753.png)after that I started routing rows and columns  ![image.png](https://cdn.hackclub.com/01a1d722-dab7-786a-aabc-5c5cb8a49230/image.png) and then routed everything to the MCU and this is how the PCB looks ![image.png](https://cdn.hackclub.com/01a1d725-8811-74c4-b1bf-b891898a3599/image.png)


##    November 17, 2026  -1.3 hours
### made the PCB Fillzone and DRC the board  
So I made the fillzone and DRC the board and this is the final look of the keyboard ![image.png](https://cdn.hackclub.com/01a1d72b-ac7c-7849-abba-cf4255c781d2/image.png) ![image.png](https://cdn.hackclub.com/01a1d72c-5520-710b-92c7-1f18cab55c77/image.png)



## November 17, 2026 - 4.75
### Making the CAD 
So I started making the CAD for the Keyboard first I made an update onto the keyboard PCb and added few connection holes on it ![image.png](https://cdn.hackclub.com/01a1e5a9-0a4c-7afd-9033-ecc0aba0869b/image.png) then I opened fusion and impoted the CAD model of the PCB and after that I sketched  the Keyboaed boundry and the Connector Holes ![Screenshot_2026-11-16_225600.png](https://cdn.hackclub.com/01a1e5a9-f732-76be-acc2-7a4a17f66c3c/Screenshot_2026-11-16_225600.png) after that I made sketch for the releif space and boundry width ![Screenshot_2026-11-16_230108.png](https://cdn.hackclub.com/01a1e5aa-5a72-7f78-9f6d-2363af7a4cce/Screenshot_2026-11-16_230108.png) then I started Extruding the actual CAD for the Base ![Screenshot_2026-11-16_230143.png](https://cdn.hackclub.com/01a1e5aa-b8cf-7d88-8898-5de349d55467/Screenshot_2026-11-16_230143.png) then I made the boundry and holes for screw ![Screenshot_2026-11-16_230412.png](https://cdn.hackclub.com/01a1e5ab-1a9b-7f26-a20f-e3a7f30186bd/Screenshot_2026-11-16_230412.png) then I made hole for the USB-C ![Screenshot_2026-11-16_231729.png](https://cdn.hackclub.com/01a1e5ab-60eb-7144-a826-6c2fb3687d93/Screenshot_2026-11-16_231729.png) after whic I started opganizing switches onto the PCB one by one ![Screenshot_2026-11-16_232906.png](https://cdn.hackclub.com/01a1e5ac-047e-7aef-8594-5b7bd0e8a588/Screenshot_2026-11-16_232906.png) Final Look ![Screenshot_2026-11-16_233525.png](https://cdn.hackclub.com/01a1e5ac-1a98-71bd-8f05-44b3c44b65d4/Screenshot_2026-11-16_233525.png) then I made few modification onto the Base CAse and this is how it looks for now ![Screenshot_2026-11-16_233733.png](https://cdn.hackclub.com/01a1e5ac-9bac-704c-98ac-1ea13a7ab0ec/Screenshot_2026-11-16_233733.png) after that I started making the sketch for the Top CASE and it took me some thime but this is how it it turns out to be ![Screenshot_2026-11-16_235757.png](https://cdn.hackclub.com/01a1e5ae-0ff4-76c0-8473-c5c14fe178bd/Screenshot_2026-11-16_235757.png) then I made The Top CASE out of it ![Screenshot_2026-11-16_235837.png](https://cdn.hackclub.com/01a1e5ae-62f0-705a-845f-d7025dd0003d/Screenshot_2026-11-16_235837.png) . I forgot to add holes for the stabalizers So I added it and updated the TOP CASE ![Screenshot_2026-11-17_000041.png](https://cdn.hackclub.com/01a1e5af-344d-73da-99b7-1966b12fec92/Screenshot_2026-11-17_000041.png) . This is how the Keyboard looks now ![Screenshot_2026-11-17_000201.png](https://cdn.hackclub.com/01a1e5af-70a1-7b10-a0c4-45d6ade1f069/Screenshot_2026-11-17_000201.png) then I Curved the edges to give the keyboard a good look and this is how the keyboar looks finally ![Screenshot_2026-11-17_000504.png](https://cdn.hackclub.com/01a1e5b0-24ab-73dc-9308-b3d4e23bb5d4/Screenshot_2026-11-17_000504.png)![Screenshot_2026-11-17_000523.png](https://cdn.hackclub.com/01a1e5b0-3722-7630-b0d5-781ce635d251/Screenshot_2026-11-17_000523.png)![Screenshot_2026-11-17_000537.png](https://cdn.hackclub.com/01a1e5b0-4783-76df-aca5-37dd3e6670d3/Screenshot_2026-11-17_000537.png)


##   November 18, 2026  - 1.8 Hours 
### Made the BOM and github
So I organized everthing that Is neccessry and then added it to the Github after that I made the BOM.csv with details of every components that I need for the Project ![image.png](https://cdn.hackclub.com/01a1e5f2-24d9-711c-9ad9-2d7a22830bb0/image.png) and then I made the Readme and with that the project comes to an END. ![image.png](https://cdn.hackclub.com/01a1e5f3-520c-7ff8-b884-bec85623f699/image.png)![Screenshot_2026-12-14_174354.png](https://cdn.hackclub.com/01a27492-2c38-7f1c-af9e-688ef0e1f932/Screenshot_2026-12-14_174354.png)![Screenshot_2026-12-14_174422.png](https://cdn.hackclub.com/01a27493-03ef-7689-b46c-6dd760a9596b/Screenshot_2026-12-14_174422.png)


## Total - 34.7 Hours 

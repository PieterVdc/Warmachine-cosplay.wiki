# Warmachine-cosplay

other pages see sidebar ----->

## intro

cosplay buildlog of the Ironman 2 version of warmachine\
--insert pic of finished cosplay--

started building after completing my first iron man costume the mk39 starboost from ironman 3, in later notes this will be what I mean when I mention the mk39\
![starbsmall](https://github.com/user-attachments/assets/9ffd07ae-8d0a-4b9c-a6c2-8bd42cfad441)

## references

started by watching the movie, and taking screenshots,\
also found [this warmachine youtube compilation video](https://www.youtube.com/watch?v=4aNuh1j124o)
first 3 minutes are of the Iron man 2 Movie, just missing the roof scene, and an earlier close up of the ex-wife missle wich screenshots are in screenshot folder

## improvements over the mk39

the mk39 leg movement is very limited, can only walk slowly and have a high chance of breaking something when walking up stairs, so that's definitly something I want to improve,\
functionality wise the mk39 led eyes, motor for the faceplate, but those were to weak to really lift the plate and a repulsor led in the right hand, 
for warmachine I'd like to so at least those, and also add thrusters with smoke and opening clap, and make the mini gun rotate\
paint wise, this time I'll go with laquer instead of acrylic\
mk39 also had some quite thin panels, with 3dprinting you can easily make them bit thicker without adding weight, greatly improving strenght, thus avoiding trips to the repair booth when used on a con

 ## model

found a close 3d model online, model wasn't made for 3d printing, so will later need to do more work to make sure that they are
started by comparing all details of the model to the references collected earlier, 
for the most part what was in the movie and model matched, found couple minor things like 
model had a part of the bacv simply missing, looks like an accidental delete, on the modelers side
![missing back](https://github.com/user-attachments/assets/6f9cf4a1-4a7b-4e7c-8caa-c7b9e020bc73)
this indent on the shoulder ![shoulder](https://github.com/user-attachments/assets/d70ebb60-4649-4cb3-ba8a-df1b578bbc39)
and on the leg, those are 2 seperate panels instead of a solid piece
![leg](https://github.com/user-attachments/assets/a3d46a9b-93d0-44d9-bc59-048e8a22f843)

leg, even though accurate to the movie seems to have the thruster intersecting with where my lower leg is supposed to be, so that part will also need to be tackled if it's going to be something I can actually wear

# Electronics
all sections will have an esp8266 or 32 wich will wirelessly comunicate with the main esp in the arm, said arm will also communicate with phone
## legs
servo, led, smoke
## arms
1 arm has display with some buttons, this will controll all other 
both arms repulors led, and smoke
## helmet
Led eyes, 2 servos for opening
## back
2 servos for thrusters, 2 leds, 1 smoke with splitter 1 lineair actuator to lift minigun
## minigun
will rotate, 
1 esp8266, 1 motor for barrel rotation, 6 leds, 1 servo for aiming, system to get electric to barrel
## front
front only contains the arc led with a battery attached



# BOM

items marked as n/a I had laying around, so didn't look for a place to buy
| Item       | Link                                                  | Note                                |
|------------|-------------------------------------------------------|-------------------------------------|
| gloves     | ..                                                    |                                     |
| servo      | ..                                                    |                                     |
| filament   | [sunlu](https://www.sunlu.com/en-fr/products/10kg-wholesale-recycled-filament-petg-3d-printer-filament-1kg-roll)                                                  |                                     |
| paint      | ..                                                    |                                     |
| esp32/8266 | n/a                                                   |                                     |
| led_eyes   | [aliexpress](https://nl.aliexpress.com/item/4001313545899.html)                                                    |                                     |
| arm display   | [aliexpress](https://nl.aliexpress.com/item/1005007800543502.html) |                     |
| smoke kits | [costronica](https://costronica.com/en-nl/product/costronica-pocket-smoke-toggle) | 5 pieces, and some connectors for them |
| arc reactor led   | [aliexpress](https://www.aliexpress.com/item/1005007582170492.html)|                 |
**minigun**
| motor                | n/a                                    |                                     |
| timing belt          | ..                                     |                                     |
| timing belt pulley   | ..                                     |                                     |
| bearing balls        | ..                                     |                                     |
| barrel_led           | ..                                     |                                     |
| random old motor shaft   | n/a  |                             |
| pvc pipe 16mm   | [hubo](https://www.hubo.be/nl/p/buis-16mm-3m-pvc-grijs/318167/)  |                             |

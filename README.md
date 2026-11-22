# Sliverflame, Propulsively Landing Model Rocket Using TVC
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/36afb56f-49d5-41ad-922f-0e3160d4698b" />

## What is this?
Sliverflame is an active-stability model rocket designed to achieve vertical, propulsive landings using standard hobby rocket motors. This project is inspired by BPS space, when he landed his model rocket, Scout F. Additionally, I am doing this orginally for stardance(stardance.hackclub.com/),
But now I moved the project over to fabricate(fabricate.hackclub.com).


## How does it work?
1. Dual-Motors config, The rocket engine mount holds two motors sequentially. The upper landing motor is securely housed completely inside the body tube. The lower ascent motor sits partially inserted (~5mm) into the bottom of the tube.
2. Thrust based seperation, Once the ascent motor burns out, the top landing motor is ignited and it pushes the ascent motor in a different direction and then immediately the rocket stabilizes.
3. Throttled landing burn, a solid motor can't be throttled by itself, so two steel paddles under the nozzle redirect part of the exhaust sideways to control how much thrust actually pushes the rocket. See [How the landing motor is throttled](#how-the-landing-motor-is-throttled).

## Progress
I have finished design for all of the parts I just need to also 3D print them and same for landing legs. I am using PETG for the TVC gimbal and for the rest I am using regular PLA.

## Hardware
Look into the files for the parts in this directory or you can check it out in onshape: https://cad.onshape.com/documents/642eb1595bbfbb88e3413de9/w/294c2c178315e1ad00baf07d/e/72f61137f22d9a471da72dad.

Also I didn't go with a PCB because it was like $308 and it is way cheaper to just wire everything physically with wires instead on a PCB. But if you do want to check out the PCB it's in Kicad/ and gerbers.zip in Production/

<img width="303" height="404" alt="image" src="https://github.com/user-attachments/assets/a768bba0-49cc-4ca7-9880-d1e85370856e" />

Here is a shorter BOM list, you can also check out the full one in [BOM.csv](BOM.csv):


| **Item / Category** | **Cost** | **Source** |
| :--- | :--- | :--- |
| **SPARKHOBBY ES3352 Servos** (×4: TVC pitch, TVC yaw, 2× throttle) | $48.28 | Amazon |
| **Custom Laser Cut Throttle Arms** (Steel 1008, 1.5 mm) | $32.66 | SendCutSend |
| **HOOVO 7.4V 2S 2200mAh Shorty LiPo Batteries** (2-pack) | $34.43 | Amazon |
| **UHT Carbon Fiber Rods** (4×500 mm) | $25.69 | Amazon |
| **Avionics & Electronics** (ESP32 2-pack, breakout board, MPU6050, BMP280, MOSFET module, 8A UBEC + 3A BEC) | $83.82 | Amazon |
| **Hardware & Miscellaneous** (PETG & PLA filament, lever connectors, wires, XT60 connectors, servo extensions, pushrods, fuses, switches, buttons, resistors, standoffs, LiPo bag, zip ties) | $140.52 | Amazon |
| **Structural Consumables** (Nichrome wire, Kraft paper, M3 threaded rods, super glue, rubber bands) | $37.45 | Amazon |
| **Subtotal** | **$402.85** | |


Not in the BOM because I am going to buy them or I have it already: the Estes F15 motors(I buy), the LiPo charger(I buy), a USB power bank(I have), a breadboard(I have), LEDs and jumper wires(I have).

## Wiring
Everything is hand-wired (no PCB), but I did make a PCB which you can check out in Production/ and Kicad/ 

### ESP32 #1: flight computer (inside the rocket)
![Rocket wiring diagram](docs/wiring_rocket.png)

*How the ESP32 ignites a motor:* each igniter (the Estes starter pushed into the motor nozzle) is wired from PYRO+ through a 1 Ω 5 W resistor to one MOSFET output. When the ESP32 sets the pyro pin HIGH (3.3 V), the MOSFET connects the igniter to ground and about 4–5 A flows from the battery through the igniter. Its bridge wire glows, lights the igniter's tip, and that lights the motor. Software holds the pin HIGH for about 1 s, then sets it LOW. This can only happen when **both** SW2 ARM is on (hardware arm) and the launch controller has armed the software (software arm). The leg-release nichrome works the same way, but it burns through the rubber band instead.

*Continuity check:* each MOSFET output also goes through a 100 kΩ / 33 kΩ divider to an ADC pin. With SW2 on and a good igniter, the pin reads about 2.1 V. With a broken igniter or SW2 off it reads about 0 V. The sense current is about 0.06 mA, far too small to fire an igniter.

The pyro pins (18, 19, 23) were picked because they stay LOW while the ESP32 boots. GPIO 0, 2, 5, 12 and 15 can twitch at power-on, so they never drive anything pyro. The analog pins are all on ADC1, because ADC2 stops working while ESP-NOW/Wi-Fi is running.

### ESP32 #2: launch controller (on a breadboard)
![Launch controller wiring diagram](docs/wiring_launch_controller.png)

A USB power bank plugs straight into the ESP32's USB port, so no extra regulator is needed. It talks to the rocket with ESP-NOW (direct ESP32-to-ESP32 radio, no Wi-Fi router).

Buttons use the ESP32's internal pull-ups (`INPUT_PULLUP`), so a pressed button reads LOW and no resistor is needed.

## How the landing motor is throttled
A solid rocket motor can't be throttled by itself, so it uses throttle arms to choke the motor which are pushed by the servos on the TVC tube, so it can revert the thrust up and slow down. 

## Software
/Production/Software/ for all the software on the rocket. This rocket will be using Arduino IDE to program it. More info will come when I finish the software. My plan for the software is when the computer turns on it goes into a waiting loop and waits until my launch controller(which is also an ESP32) sends a signal to arm the rocket. The rocket then enters in a arm loop. it waits for the launch button to be pressed at the same time as the arm button, once it does it sends ignition to the first rocket motor, and when there is acceleration spike, it changes the variable motor1igntiontrue and then, It enters a Flight Loop. In the Flight loop it will use some math and the IMU gyroscope data, to see if the rocket is about to tilt over, if it is change the TVC orienatation to an opposite of the direction it's falling for a slight bit to get it back to stable, continuing to do those readjustments until the first motor burns out. It check's if the rocket is fine like if it crashed or if something else happened if did it will abort the flight and just fall (not that high). For the landing part is that it will ignite the top motor (landing motor) to push out the ascent motor and the TVC mount to angle one direction for just a bit and then re-stabilize immediately. Final part is just using the TVC loop and once it almost reaches the ground, throttle the motor (or also throttle it at the spike of the burn to prevent the rocket from going up). And finally then deploy landing legs via the nichrome wire and rubber band by burning it and then landing (hopefully).

## Safety Stuff
Since the rocket motor inside the tube can melt the TVC_Tube I am going to add some kraft paper inside so even if the exhaust touches inside the tube it will actually burn the paper and the throttle arms are made from Steel 1008 so I think its good. Additionally, I added software and hardware arming for the rocket motor, and I have to press both the Launch and Arm button to launch, so there is no way for me to accidentantly to ignite it.

You can use this project however you'd like.

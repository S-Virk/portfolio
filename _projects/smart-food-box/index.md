---
layout: post
title: Portable Smart Food Storage Box
description: An insulated, bike-mounted food storage prototype that displays internal temperature and tracks lid open/close events. 
skills:
  - AutoCAD
  - Laser cutting
  - 3D printing
  - Raspberry Pi Pico
  - MicroPython
  - I²C
  - Sensor integration
main-image: /box-top.jpg
---

#### GE1501 Cornerstone of Engineering
Fall 2026

#### Primary contribution
Contributed to design, fabrication, electronics integration, and technical documentation; led the [project report](https://docs.google.com/document/d/1ka_LA4UconZPmAPdxjg1nwi9hvaP6E4z/edit?usp=sharing&ouid=110529113237137007937&rtpof=true&sd=true)){:target="_blank"}.

### PROJECT AT A GLANCE

| **11 × 9 × 8 in** | **$17** | **3** | **2** |
|:---:|:---:|:---:|:---:|
| Approx. enclosure size | Direct material cost | Clamp sizes | Sensing functions |

---

## 01 DESIGN DEVELOPMENT

### Problem definition and concept selection
Bike and scooter couriers transport food for extended periods. Checking food conditions by opening the container releases heat and requires the rider to stop and inspect the contents. The project explored a compact insulated enclosure that could provide temperature information without opening the lid. The box also counts each time the lid is opened and closed, so customers can see how many times the box was accessed during delivery and spot possible tampering.


| **CONCEPT 01** | **CONCEPT 02** | **CONCEPT 03** |
|---|---|---|
| Tilting drink tray<br>*Dropped* | Brake-light storage box<br>*Dropped* | Monitoring food box<br>**Selected** |
| A tray designed to keep a drink level over bumps. The mechanism was too complex for the project timeline. | A rear-mounted box with automatic brake lights. Routing and protecting wires along the bicycle made the design difficult to implement. | An insulated box with temperature monitoring and lid-event tracking, using a simpler electronic system. |

### Mechanical design and fabrication
The enclosure was made from laser-cut wood and lined with 6 mm EVA foam and reflective bubble insulation. 3D-printed hinges support the lid, a printed housing protects the LCD, and adjustable printed clamps were designed in 25, 32, and 40 mm sizes for different bicycle frame diameters.

{% include image-gallery.html images="cad-drawing.png, box-interior.jpg" height="360" %}
<span style="font-size: 13px">AutoCAD orthographic drawing of the enclosure and clamp geometry (left); reflective bubble insulation over the EVA foam lining (right).</span>

### Materials and cost
The project used $17 of the $40 budget: $7 for wood and $10 for insulation. Other components and fabrication resources were sourced from existing supplies or the makerspace.

---

## 02 ELECTRONICS & SYSTEM INTEGRATION

### Embedded monitoring system
A Raspberry Pi Pico runs the system in MicroPython. The temperature circuit converts thermistor resistance into an analog voltage, which the Pico reads and processes before displaying the result on a 16 × 2 LCD.

| **01 TEMPERATURE INPUT** | **02 ANALOG CONVERSION** |
|---|---|
| A thermistor and 10 kΩ resistor form a voltage divider. Temperature changes the thermistor resistance and therefore the measured voltage. | The Pico ADC reads the voltage at GP26 and converts it into a digital value. |
| **03 SOFTWARE PROCESSING** | **04 DISPLAY** |
| MicroPython averages 20 readings to reduce noise and converts the measurement to Celsius using the thermistor’s β equation (β = 3950). | The processed temperature and lid-event count are sent to the 16 × 2 LCD over I²C. |

### Lid-event tracking
A PIR motion sensor connects to the Pico input at GP2. The program detects sensor events and updates the lid-event count shown on the LCD. The updated version tracks lid opening and closing activity rather than only displaying a simple object-added or object-removed message.

{% include image-gallery.html images="breadboard.jpg" height="400" %}
<span style="font-size: 13px">Raspberry Pi Pico wired to the sensor and display components on a breadboard.</span>

### Implementation note
The temperature-reading routine began with examples from the FYE Pico Booklet (circuits 9, 10, and 14) and was combined into the project program with AI assistance, as disclosed in the original project documentation.

---

## 03 ITERATION & REFLECTION

### Improvement after the initial demonstration

| **INITIAL VERSION** | **UPDATED VERSION** |
|---|---|
| At the Design Expo, the screen alternated between “Object put in” and “Object taken out” when the sensor detected motion, with a cooldown to reduce repeat triggers. This did not provide a useful record of box activity. | The system now counts lid opening and closing events. This addresses a limitation identified in the original report and provides a more useful indication of how frequently the box has been accessed. |

### What I would improve next
- Validate temperature readings against a reference thermometer and measure response time under different conditions.
- Add an indicator for extended periods in the food-safety temperature danger zone.
- Strengthen the enclosure and replace the current clamps with a more secure mounting design, then conduct load testing.
- Improve moisture protection for the electronics and add a more secure lid latch.
- Display the time of the most recent lid opening.

{% include image-gallery.html images="poster.jpg" height="400" %}
<span style="font-size: 13px">Project tri-fold poster presented at the Design Expo, December 2026.</span>

### Key takeaways
Early physical mockups can reveal fit and wiring issues before fabrication. Integrating several individually working circuits requires careful attention to timing and sensor behavior. Documenting wiring during assembly also makes troubleshooting and rebuilding much more efficient.

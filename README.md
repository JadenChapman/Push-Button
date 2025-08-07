# Push Button

A simple Arduino project where pressing a single button lights up **three LEDs** simultaneously. When the button is released, all LEDs turn off. This beginner-friendly project demonstrates basic input (button) and output (LEDs) interaction using digital pins.

---

## 📝 Description

This project is designed to help beginners understand how to work with **digital input** (a push button) and **digital output** (LEDs) on the Arduino platform. It shows how to use a button to control multiple outputs at once using a breadboard and common components.

---

## 🔧 Components Used

| Quantity | Component                  |
|----------|----------------------------|
| 1        | Arduino Uno                |
| 1        | Breadboard                 |
| 1        | Push Button                |
| 3        | LEDs (any color)           |
| 4        | Resistors (3×220Ω, 1×10kΩ) |
| 8        | Jumper Wires               |

---

## ⚙️ Installation & Setup

1. **Connect the LEDs**:
   - Place the three LEDs on the breadboard.
   - Connect each LED's anode (+) to a digital pin on the Arduino (e.g., D2, D3, D4).
   - Connect a 220Ω resistor from each LED cathode (-) to the ground rail on the breadboard.

2. **Wire the Push Button**:
   - Place the button across the central channel of the breadboard.
   - Connect one side of the button to 5V.
   - Connect the other side to a digital pin (e.g., D7) **and** to ground via a 10kΩ pull-down resistor.

3. **Power the Breadboard**:
   - Connect the Arduino 5V and GND to the breadboard power rails.

4. **Upload Code**:
   - Use the Arduino IDE or Web Editor.
   - Upload your `.ino` sketch that checks for the button press and controls the LEDs accordingly.

---

## 💡 How It Works

- **Default state**: The button is not pressed. The pull-down resistor keeps the input LOW. All LEDs remain **off**.
- **Button pressed**: The input pin reads HIGH. The Arduino sets all three LED pins to HIGH, turning them **on**.

### Example Logic (Pseudocode):

if (digitalRead(buttonPin) == HIGH) {
    turnOnAllLEDs();
} else {
    turnOffAllLEDs();
}

## 📷 Images / 🎥 Videos


Demo Video (https://drive.google.com/file/d/1QaSX4vQ3d6KTMMfO7oBr-oPxJBPpJSZF/view)

## 🔗 Simulation Links

Tinkercad Simulation (https://www.tinkercad.com/things/3XTPtC8jS5o-copy-of-pushbutton/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fcircuits)



## 🙌 Credits
Project by: Jaden Chapman

Inspired by: Basic Arduino tutorials

Tools used: Arduino IDE, Breadboard, and a curiosity for electronics 🤖

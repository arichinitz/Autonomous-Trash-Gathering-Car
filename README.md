# Autonomous Trash-Gathering Car

**1st place, CIJE Hackathon [Verify: 2024 or 2025]** · Built in 5 hours

An autonomous car that finds mini green trash bins with an AI camera, drives to them, and collects them with no human input.

## Challenge
Build a car that locates and gathers small green trash bins on its own. The team that collected the most bins won.

## Hardware
| Part | Role |
|---|---|
| Arduino [TODO: board model] | Main controller |
| DFRobot HuskyLens (color recognition mode, I2C) | Detects the target bin by its learned color ID |
| Dual H-bridge motor driver (ENA/IN1-IN4, ENB) | Drives two DC motors independently |
| 2× DC motors | Differential drive |
| Collection mechanism [TODO: describe] | Gathers the bin |
| Battery pack [TODO: voltage] | Power |

## Software
- Arduino IDE, C++
- `HUSKYLENS` library over I2C (`Wire`)
- Code: [`hackathon2024CarCode.ino`](hackathon2024CarCode.ino)

## How it works
1. **Search:** the car spins in place in short pulses (100 ms on, 300 ms pause) and checks the HuskyLens after each pulse for color ID 1.
2. **Steer:** once the bin is found, the car checks its horizontal center (`xCenter`, 320 px frame). Below 140 it turns left, above 180 it turns right, and between them it drives straight. The 140-180 band keeps it from correcting on every small offset.
3. **Collect:** the car keeps correcting until it reaches the bin. [TODO: how the bin is picked up]

Motors run at a fixed PWM of 200/255.

## How to run
1. Train the HuskyLens on the green bin in Color Recognition mode so it is saved as ID 1.
2. Upload `hackathon2024CarCode.ino` from the Arduino IDE.
3. Connect the battery. The car starts searching on its own.

| Pin | Function |
|---|---|
| 3 / 6 | ENA / ENB (motor speed) |
| 4, 5 | IN1, IN2 (motor 1 direction) |
| 7, 8 | IN3, IN4 (motor 2 direction) |

## Results
Collected the most bins at the hackathon and won 1st place.

## Status
Complete. Built for a one-day competition.

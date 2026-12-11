# Traffic Racer for ESP32-2432S028 (CYD)

A 4-lane touchscreen traffic racing game for the **ESP32-2432S028** ("Cheap Yellow Display") board. This was my first ESP32 project, and my little brother loves it!

![Game photo](images/photo1.jpeg)

## Features

- 4-lane road, controlled by tapping the left or right side of the screen
- F1-style start lights with the RGB LED flashing along
- Oncoming cars, lorries and buses
- Speed increases the longer you survive
- Score and time tracking
- Best score and best time saved in flash memory, so they survive a restart
- Crash animation, then a Retry / Menu screen

## Hardware

- ESP32-2432S028 board (2.8" ILI9341/ST7789 touchscreen, two USB ports)
- USB cable

No extra wiring is needed.

## Software

- Board: **ESP32 Dev Module**
- Library: **LovyanGFX**
- `Preferences` (built into the ESP32 core)

## How to upload

### Option 1: Arduino IDE
1. Install the **ESP32** board package (Boards Manager).
2. Install **LovyanGFX** (Library Manager).
3. Open `traffic_racer.ino`.
4. Select **Tools > Board > ESP32 Dev Module** and choose your COM port.
5. Click **Upload**.

### Option 2: Norvi Neural Studio
1. Open [ide.norvi.io](https://ide.norvi.io).
2. Open the project, select the ESP32 board, then build and flash.
3. I connected it to Claude AI through an MCP connector, which can write code, change board settings, then build and flash automatically.
4. 
![IDE photo](images/photo2.jpeg)

## How to play

- Tap the **left half** of the road to move left.
- Tap the **right half** to move right.
- Avoid the oncoming traffic.
- Tap **EXIT** on the side panel to go back to the menu.

## Troubleshooting

| Problem | Fix |
|---|---|
| Colours look negative | Set `p.invert = true;` |
| Red and blue are swapped | Set `p.rgb_order = true;` |
| Screen glitches | Lower `b.freq_write` to `20000000` |
| Touch is off-target | Adjust `X_MIN`, `X_MAX`, `Y_MIN`, `Y_MAX` |
| Upload fails | Hold the **BOOT** button while uploading |

## Ideas for the future

- Sound effects
- Power-ups
- Difficulty modes
- High-score table

## Credits

- Built as a beginner project with help from Claude AI and Norvi Neural Studio
- Graphics library: [LovyanGFX](https://github.com/lovyan03/LovyanGFX)

## License

MIT License. Feel free to use, modify and share.

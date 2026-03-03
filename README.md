# ⛏️ Forge Auto-Sell Macro

A powerful game automation application designed for the Roblox game "Forge". This macro automates selling items, mining operations, and tracking your progress via Discord webhooks to make your grind completely hands-free.

Works for World 1, World 2 & World 3

Creator - JeeT-149

Special Credits - AsphaltCake

## ✨ Features

* **Automated Selling System:** Uses OpenCV for template-based item recognition and automates the exact click sequence to sell your items.
* **Automated Mining:** Choose between "Only Mine" and "Mine+Kill" modes, featuring a continuous mining loop.
* **OCR Ore Detection & Anti-AFK:** Uses Tesseract OCR to detect ore notifications and automatically presses the 'W' key to prevent AFK kicks.
* **Discord Webhook Integration:** Tracks your session profit and ore counts, sending formatted embeds and screenshots directly to your Discord server.
* **UI Position Setup Wizard:** Features an easy 8-step guided setup to configure all your in-game clicking positions.
* **Smart Image Management:** Click and drag to capture custom item images, and set custom keep amounts for each item.
* **Global Hotkeys:** Start, stop, or manage the macro with customizable key bindings that work system-wide.

## 📋 Prerequisites

Before getting started, ensure you have the following:

* **Tesseract OCR:** Needs to be installed on your system. [Tesseract-OCR Download](https://github.com/tesseract-ocr/tesseract)
* **Sell Anywhere Gamepass:** Required in-game for the macro to function properly.
* **Support the Project:** Please star the repository on GitHub! [Github Repository Link](https://github.com/JeeT-149/ForgeMacro-Release)

## 🚀 Setup & Installation

1. **Download & Extract:** Download the release file. **You must place the release file in a dedicated folder before opening it.**
2. **Support the Creator:** Once opened, take a moment to star the GitHub repository!
3. **Configure UI Positions:** Click the orange **Setup UI positions** button. Follow the on-screen dialog box instructions, which will tell you exactly where to click to set up your UI positions.
4. **Add Ore Images:** Add images of the specific ores you want to sell.
* *Important:* If you do not want to sell a specific ore, **do not** add its image!
* *Keep Amounts:* You can choose to keep a specific amount of an ore by adding the number as a multiple of 5.
5. **Set Mining Preferences:** Adjust your **Mining Wait** and **Mining Mode** according to your playstyle.

## 🏃‍♂️ Auto-Movement Setup (For World 2)

If you are mining in World 2, follow these exact steps to prevent your character from being unable to mine rocks:

1. **Link Tesseract:** Set the Tesseract path to where you installed it.
*(Example: `C:\Program Files\Tesseract-OCR\tesseract.exe`)*
2. **In-Game Settings:** Head over to your Forge settings and disable the **"Show item on notification"** option.
<img width="410" height="311" alt="image" src="https://github.com/user-attachments/assets/e8e496be-eb09-4a72-ac2d-714fac51ef92" />

3. **Set Detection Area:** Click the blue **Select Ore Detection Area** button and select the area on your screen as shown below.
<img width="560" height="302" alt="image" src="https://github.com/user-attachments/assets/116966f7-b4e7-481c-8a88-76efbc3acdb6" />

4. **Configure Movement:**
* Enable the **Auto move forward** option.
* Set **Movement Frequency** to `180` (This is the time interval to move forward).
* Set **Movement Duration** to `50` (This is the time the player moves. We recommend setting this between 50-200).



## 🔔 Discord Webhook

Click on **Enable Webhook** and paste your Discord Webhook URL. This allows the macro to send screenshots of your ores directly to your server (Note: the screenshot feature may occasionally have minor hiccups, but it gets the job done!).

## 📄 License & Terms of Use

This software is free to use and modify, operating under a custom permissive license. By downloading and using this automation software, you agree to the following terms:

* **Free Personal Use:** You are completely free to use and modify this macro for your personal gameplay.
* **Attribution Required:** If you choose to share, modify, or redistribute this software, you must explicitly credit **JeeT-149** as the original creator.
* **No Claiming Ownership:** You may not redistribute or re-upload this software and claim it as your own work.

If you found this macro helpful, please consider supporting the project by starring the [ForgeMacro-Release Repository](https://github.com/JeeT-149/ForgeMacro-Release)!

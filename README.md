<div align="center">

# Aviator Predictor Bot

**Analyze crash patterns and automate cashouts in real-time.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Predictor-orange) ![License](https://img.shields.io/badge/License-MIT-green)

</div>

You watch the multiplier climb, hesitate for a split second, and the plane flies away. Your balance drops while you second-guess the exit. This tool removes the hesitation. It tracks the round history, calculates the probable crash point based on visible trends, and executes the cashout before the spike ends. No more gut feelings. Just data.

## 🚀 Quick start

1. Download the `aviator-predictor-bot.zip` archive from the section below.
2. Extract the contents to a folder on your desktop.
3. Run `AviatorBot.exe` as administrator while your browser is closed.
4. Open your preferred casino site, load Aviator, and press `F1` to activate the overlay.

No compiler needed. No driver installation. It runs as a standalone user-space application.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows may flag the executable because it is unsigned. Add the extraction folder to your antivirus exclusions to prevent deletion.
*   **VC++ Redistributable:** If the app fails to start, install the latest Microsoft Visual C++ Redistributable package.
*   **Close Overlays:** Disable Discord, MSI Afterburner, or RivaTuner overlays. They can conflict with the screen reading module.
*   **Display Mode:** Use borderless windowed mode for the browser if the overlay does not appear immediately.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 📊 **Pattern Analysis** | Tracks last 50 rounds, identifies streaks, and suggests safe multipliers (1.1x - 2.0x). |
| ⚡ **Auto-Cashout** | Triggers cashout at set multiplier (e.g., 1.5x) with <50ms reaction time. |
| 🎯 **FOV Tracker** | Monitors specific screen region for multiplier changes, ignoring UI clutter. |
| 🔔 **Sound Alerts** | Plays a beep when probability of high crash (>10x) exceeds threshold. |
| 📝 **Session Log** | Saves every round result, predicted vs actual, and profit/loss to CSV. |
| 🔄 **Auto-Bet** | Optional auto-bet placement with configurable base amount and martingale limits. |

## ⚙️ Settings that matter

*   **Safety Margin:** Set this to 0.1x below your target. If you want 2.0x, set trigger to 1.9x. Network lag is real.
*   **History Depth:** Default is 50 rounds. Increasing this slows down the initial scan but improves trend accuracy.
*   **Bet Amount:** Hardcode your base bet in the settings. Do not change it manually during auto-mode.
*   **Stop-Loss:** Define a maximum loss per session. The bot stops all activity when this limit is hit.

## 🙋 Who it's for

*   **Grinders:** You play for hours and need consistent small wins rather than risky jackpots.
*   **Data Players:** You trust statistics over luck and want a log of every decision.
*   **Multi-Tabbers:** You run multiple instances and need automated management for each.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10/11 (64-bit) |
| **Runtime** | .NET 6.0 Desktop Runtime |
| **Rights** | User-space (Admin recommended for overlay) |
| **Anti-Cheat** | None (Browser-based), but account risk exists |
| **Disk** | 50 MB free space |

## 💡 Tips

*   **Start Small:** Test the auto-cashout with minimum bets for 20 rounds to calibrate your network latency.
*   **Avoid High Multipliers:** The bot is most accurate in the 1.1x - 3.0x range. High variance rounds are unpredictable by design.
*   **Check Connection:** A stable ping is critical. If your internet lags, the auto-cashout will fail regardless of the software.

> **Warning:** Online casinos update their client-side code frequently. This tool reads screen pixels and DOM elements. If the layout changes, the bot may break. Always test on a demo account first. Gambling involves financial risk. Never bet money you cannot afford to lose.

## ❓ FAQ

<details>
<summary>Will I get banned?</summary>
This tool operates externally by reading screen data. It does not inject code into the game server. However, casinos prohibit automation in their Terms of Service. Use a secondary account.
</details>

<details>
<summary>Why does Defender flag it?</summary>
The executable is unsigned. Antivirus software heuristically flags unknown tools that interact with other windows. Add an exclusion for the folder.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes, to read the screen buffer and simulate key presses reliably across different applications. Run as administrator.
</details>

<details>
<summary>Does it survive a game update?</summary>
If the casino changes the HTML structure or canvas rendering, the bot may lose track of the multiplier. Updates to the bot will be released to match these changes.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. You can save different configurations for aggressive (high risk) and conservative (low risk) strategies and switch them with hotkeys.
</details>

<details>
<summary>Where are configs stored?</summary>
All settings and logs are saved in the `config.json` and `logs/` folder within the application directory.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on hotkey** | Ensure the bot is running as Admin. Check if the hotkey is bound in `config.json`. |
| **Cashout is late** | Reduce the target multiplier by 0.1x to account for network delay. |
| **Overlay missing** | Disable hardware acceleration in your browser settings. Restart the browser. |

## 📥 Download

1. Click the link below to download the latest build archive.
2. Extract the files to a new folder.
3. Run the executable and follow the setup instructions.

👉 **[Get the latest build](https://aviator.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Spribe or any casino operator.

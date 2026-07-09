# DepixClicker 🖱️
AutoClicker but NO VIRUS!

A lightweight and modern auto-clicker for Windows 11, featuring a sleek dark-themed UI and low-latency performance using native Windows APIs.
🚀 Features

    Modern UI: Custom-rendered interface with rounded corners and a polished dark theme.

    Low Latency: Uses native Windows hooks for near-instant response to hotkeys.

    Portable: Zero-install required—just run the .exe and you're ready to go.

    Configurable: Automatically saves your preferences for a seamless experience.

🛠 Tech Stack

    Language: C#

    Framework: .NET Framework 4.7.2+

    UI: GDI+ (Custom Rendering)

📥 How to Run

    Download the latest release from the Releases page.

    Extract the archive to your preferred directory.

    Run DepixClicker.exe.

    Use F8 to toggle the clicker on and off.
  
🛡 Note on False Positives

You might notice that some antivirus engines on VirusTotal flag this application as suspicious. This is common for custom-developed software for the following reasons:

    Lack of Digital Signature: As an independent developer, I do not have a paid Code Signing Certificate. I have not paid for a commercial software license/signature, so Windows and antivirus software often treat unsigned .exe files as "unknown" or "untrusted."

    System-Level Hooks: The application uses WinAPI to simulate mouse clicks and monitor keyboard input. These behaviors are frequently used by malicious software, causing heuristic analysis engines to trigger false-positive detections.

    Heuristic Analysis: Since the code is not widely distributed or "whitelisted" by antivirus vendors yet, automated heuristic scanners may flag it based on its behavior rather than malicious intent.

Rest assured, this code is open-source, and you can inspect every line of it in this repository to verify its safety.

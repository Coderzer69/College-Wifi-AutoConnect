# ABES WiFi Auto Login

> Seamlessly connect to the ABES campus network without manually logging into the captive portal every time.

## Overview

ABES WiFi requires users to authenticate through a captive portal whenever they connect to the campus network. Repeatedly opening a browser and entering credentials can be inconvenient, especially when reconnecting multiple times throughout the day.

This project automates the entire process by:

- Connecting to the **ABESEC** WiFi network.
- Detecting when the connection is established.
- Automatically authenticating with the campus captive portal.
- Restoring internet access without any manual interaction.

Once configured, the script handles authentication in the background, allowing a truly plug-and-play WiFi experience.

---

## Features

- Automatic connection to the ABESEC WiFi network
- Automated captive portal authentication
- One-time credential configuration
- No browser interaction required
- Lightweight PowerShell implementation
- Fast and reliable login process
- Can be configured to run automatically at system startup

---

## How It Works

The script performs the following steps:

1. Connects to the **ABESEC** wireless network.
2. Waits until Windows confirms a successful connection.
3. Creates an authenticated web session.
4. Generates the required login timestamp.
5. Sends authentication credentials to the campus portal.
6. Grants internet access automatically.

The entire process typically completes within a few seconds.

---

## Requirements

### Operating System

- Windows 10 / 11

### Software

- Windows PowerShell 5.1 or later

### Network

- Existing ABESEC WiFi profile saved on the device
- Valid campus WiFi credentials

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/abes-wifi-auto-login.git
cd abes-wifi-auto-login
```

### Configure Credentials

Open the PowerShell script and replace the placeholder values with your own credentials.

```powershell
$username = "YOUR_ENROLLMENT_NUMBER"
$password = "YOUR_PASSWORD"
```

> Never commit your personal credentials to GitHub.

---

## Usage

Run the script manually:

```powershell
powershell -ExecutionPolicy Bypass -File wifi-login.ps1
```

If authentication is successful, internet access will be restored automatically.

---

## Automating on Startup

For a fully hands-free experience, configure the script to run automatically when Windows starts.

### Task Scheduler Setup

1. Open **Task Scheduler**
2. Select **Create Task**
3. Add a trigger:
   - **At log on**
4. Add an action:
   - Program:
     ```text
     powershell.exe
     ```
   - Arguments:
     ```text
     -ExecutionPolicy Bypass -File "C:\Scripts\wifi-login.ps1"
     ```

After setup, WiFi authentication will occur automatically whenever you sign in.

---

## Project Structure

```text
.
├── wifi-login.ps1
├── README.md
└── LICENSE
```

---

## Security Considerations

- Credentials are used solely for authentication with the official campus portal.
- Do not publish personal credentials in source control.
- Consider storing credentials securely using Windows Credential Manager for production use.
- This project does not collect, transmit, or share user data with third parties.

---

## Use Cases

Ideal for:

- Students who reconnect to campus WiFi multiple times a day
- Laptop users moving between classrooms and labs
- Users tired of repeatedly entering portal credentials
- Anyone seeking a seamless campus internet experience

---

## Disclaimer

This project is intended exclusively for users who already possess authorized access to the ABES campus network.

Users are responsible for ensuring compliance with their institution's network policies and acceptable-use guidelines.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a Pull Request

---

## License

This project is licensed under the MIT License.

---

### Connect Once. Authenticate Automatically. Stay Productive.


# PI-VA — Raspberry Pi Vulnerability Assessment Scanner

PI-VA is a Raspberry Pi-based vulnerability assessment scanner designed to help users assess the security of systems they own or have permission to test.

## Features

- Network scanning using Nmap
- Vulnerability detection using Nuclei
- Web server scanning using Nikto
- Web-based dashboard
- Live scan progress
- PDF scan reports
- Scan history
- Password-protected dashboard
- Systemd service support for automatic startup

## Technologies Used

- Python
- Flask
- Nmap
- Nuclei
- Nikto
- Raspberry Pi OS
- Linux systemd

## Requirements

- Raspberry Pi 3B+ or newer
- Raspberry Pi OS
- Internet connection
- At least 1.5 GB free storage
- SSH access (for remote setup)

## Installation

Extract the project archive:

```bash
tar -xzf PI-VA.tar.gz
cd pi-va-scanner
```

Run the setup script:

```bash
chmod +x setup.sh systemd_setup.sh
./setup.sh
```

## Run the Application

Activate the Python virtual environment:

```bash
source venv/bin/activate
```

Start the application:

```bash
PI_VA_PASSWORD=YourStrongPassword python3 app.py
```

Open the dashboard in your browser:

```text
http://RASPBERRY_PI_IP:5050
```

Replace `RASPBERRY_PI_IP` with your Raspberry Pi's actual IP address.

## Automatic Startup (Optional)

To configure the application as a systemd service:

```bash
PI_VA_PASSWORD=YourStrongPassword ./systemd_setup.sh
```

Check the service status:

```bash
sudo systemctl status pi-va-scanner
```

## Security Notice

Use PI-VA only on systems and networks that you own or have explicit permission to assess.

## Author
Sudhxrshxn


=======
# PI-VA


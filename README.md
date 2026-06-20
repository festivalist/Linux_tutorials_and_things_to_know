# Linux_tutorials_and_things_to_know

## Set system to auto login specific user (useful for headless systems)
- open file `sudo systemctl edit getty@tty1.service`
- add this on top where it belongs
```
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin pi --noclear %I $TERM
```
- reload daemon
```
sudo systemctl daemon-reload
sudo systemctl restart getty@tty1.service
```

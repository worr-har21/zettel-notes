Got virgl GPU passthrough working on a Pixel 10 Pro XL running Android 16.

The key part of /mnt/internal/linux/vm_config.json:

"gpu": {
    "backend": "virgl",
    "context_types": [
        "virgl",
        "cross-domain"
    ]
}
Running a custom GKI 6.12 guest kernel built from AOSP common-android16-6.12.

glxinfo inside the VM:

OpenGL renderer: zink Vulkan 1.3(PowerVR D-Series DXT-48-1536 MC1)
OpenGL version: 4.5 (Compatibility Profile) Mesa 25.0.7
The terminal (ttyd) is served over HTTPS with a pure black theme and font size 14. To replicate, edit the service file:

sudo nano /etc/systemd/system/ttyd.service

Change ExecStart to:

ExecStart=/bin/bash /usr/local/bin/ttyd-start.sh

Then create sudo nano /usr/local/bin/ttyd-start.sh:

sudo nano /usr/local/bin/ttyd-start.sh

#!/bin/bash
exec /usr/local/bin/ttyd \
  --ssl \
  --ssl-cert /etc/ttyd/server.crt \
  --ssl-key /etc/ttyd/server.key \
  --ssl-ca /mnt/internal/ca.crt \
  -t disableLeaveAlert=true \
  -t fontSize=14 \
  -t 'theme={"foreground":"#ffffff","background":"#000000","black":"#000000","red":"#ff5555","green":"#50fa7b","yellow":"#f1fa8c","blue":"#bd93f9","magenta":"#ff79c6","cyan":"#8be9fd","white":"#ffffff","brightBlack":"#555555","brightRed":"#ff6e6e","brightGreen":"#69ff94","brightYellow":"#ffffa5","brightBlue":"#d6acff","brightMagenta":"#ff92df","brightCyan":"#a4ffff","brightWhite":"#ffffff"}' \
  -W /bin/bash -c "exec su - droid"

sudo chmod +x /usr/local/bin/ttyd-start.sh

sudo systemctl daemon-reload && sudo systemctl restart ttyd.service
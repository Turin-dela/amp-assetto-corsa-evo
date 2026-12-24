# Assetto Corsa EVO template for CubeCoders AMP

## Install (Linux host)
1. Create a public GitHub repository and upload all files from this folder to its root (branch `main`).
2. In AMP (ADS): Configuration > Instance Deployment > Configuration Repositories, add `YourGitHubName/YourRepo:main`, then click Fetch.
3. Create a new "Assetto Corsa EVO" instance. Run it in a container (recommended): the image cubecoders/ampbase:wine-stable has Wine, and the other packages are added by the template.
4. Click Update and sign in to Steam. Use an account that owns Assetto Corsa EVO.
5. Set server type, tuning, passwords, track and cars, then Start.

Without containers, install on the host first (Debian/Ubuntu): `sudo apt install python3 xvfb xauth libgl1-mesa-dri`, plus Wine from winehq.org.

Open the Game Port (9700 TCP and UDP) and HTTP Port (8080 TCP) in the firewall and router.
Settings take effect on the next start. The host must be x86_64.

## Status
Not yet tested on a live AMP instance or with the real server program.
The launch data format follows https://github.com/zino1337/acevo-server (MIT), which runs the server with Proton; this template uses AMP's Wine image instead.
Free Roam, entry lists and per-car ballast are not included.

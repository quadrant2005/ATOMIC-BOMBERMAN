ATOMIC BOMBERMAN v1.18 - IN-GAME MENU + MULTIPLAYER
====================================================

FILES (all in this folder)
  AtomicBomberman_v1.17.html             your original - NOT touched, still plays offline exactly as before
  AtomicBomberman_v1.18_multiplayer.html the new version (menu + multiplayer)
  abdata.js                              the original game graphics/sounds (shared by both versions)
  bomber_server.py                       the lobby/relay server for multiplayer
  run_bomberman_server.bat               double-click to start the server

OFFLINE / SINGLE PLAYER
  Open AtomicBomberman_v1.18_multiplayer.html directly (double-click) - it plays like v1.17.
  Multiplayer is only needed if you want other people.

THE NEW IN-GAME MENU  (Esc, or the gear button, any time)
  Resume game / Restart round / Multiplayer / Settings & controls / Powerup guide /
  Map editor / Fullscreen / Quit to title.
  In single player the menu pauses the game. Online, the game keeps running while it is open.

PLAYING ON YOUR LAN
  1. On ONE PC (the "server PC") double-click run_bomberman_server.bat.
     It prints addresses such as  http://192.168.1.50:8766/
     (First run: Windows Firewall asks about Python - tick "Private networks" and Allow.)
  2. EVERYONE (including the server PC) opens that address in a browser.
  3. Esc -> Multiplayer. One person clicks "Host a new game" and gets a 4-letter room code.
     The others click Join next to the game in the list (or type the code).
  4. Host picks the stage, how many CPU opponents to add, CPU difficulty and how many wins
     decide the match, then clicks Start match. Up to 4 people; free slots can be CPUs.
  5. Controls are the same as single player (arrows/WASD, Space = bomb, K/X/Shift = action).

PLAYING OVER THE INTERNET
  Option A - host at home: on your router forward TCP port 8766 to the server PC, then give
  friends  http://<your public IP>:8766/  (search "what is my IP"). Use a room password
  (Multiplayer screen) so strangers cannot join.
  Option B - run bomber_server.py on a VPS/cloud machine and everybody browses to it.
  Notes: traffic is plain http/ws (not encrypted). If you put it behind an https proxy
  (nginx, Caddy, Cloudflare tunnel) the page uses wss:// automatically.
  The server only relays messages; one game needs roughly 100 kbit/s per player.
  Handy options:  --port 9000   --listen 127.0.0.1 (this PC only)   --max-rooms 5

HOW IT WORKS
  The HOST's browser runs the real game (rules, CPUs, bombs, diseases). Guests send their key
  presses to it and get the game picture back about 30 times a second. Your own movement is
  predicted on your screen so it stays snappy even at 100+ ms ping. The corner shows
  "ONLINE <code> ping N ms". bomber_server.py is the Bomberman equivalent of the Maze bridge:
  browsers cannot do UDP, so a small server in the middle does the networking.

GOOD TO KNOW
  - If the host leaves, the game ends for everybody (guests are told why).
  - If a guest leaves mid-match, a CPU takes over that player.
  - The Gold Bomberman bonus wheel is skipped online. After the match everyone returns to the lobby.
  - Host's custom maps (map editor) can be chosen online; guests do not need them.
  - Players cannot join a match already in progress.
  - Keep the host's browser window open. A background timer is built in so a hidden tab should
    keep running, but a minimised or sleeping PC will freeze the game for everybody.
  - You can also open the page from a file and type the server address into the Multiplayer
    screen (default ws://127.0.0.1:8766/ws).


Disclaimer: this has been tested only on the following games (my configs are included):
1. Witcher 2 
2. Sid Meier's Pirates! 
3. Disco Elysium
I've no clue if it will work for other games, but there's a chance.
PS: If someone uses this ever: please let me know what happened


How to run this w/out the UI:

1. ./add mygame /path/to/game.exe 
give the name and the path to the .exe
2. you will be asked to add a runner
pick one that you already have 
or pick "Download one" which will provide with a list
3. ./play mygame
play the game
4. nano or vim or whatever ~/.config/asahi-launcher/games/mygame.conf
you will probably need to edit this

Good-to-know stuff:

1. VARS is like Steam's launch options, ARGS goes after the .exe
for example:
VARS=(DXVK_HUD=fps DXVK_FRAME_RATE=60)
ARGS=(-windowed)
2. if the path contains !, use single quotes or press Tab
3. Roughly how it works:

config → muvm → umu → ARM64 Proton → game
or
config → muvm → x86 Wine → game
4. pkill -f muvm is the exit command


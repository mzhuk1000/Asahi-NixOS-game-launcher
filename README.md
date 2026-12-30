![Launcher Preview](launcher_preview.png)

Hello this is my game launcher for Asahi NixOS, which I run on an M1 Pro mac. 
It was designed to run DRM-free Windows games using ARM64 Proton or x86 Wine. 
I get my games from GOG (moooostly). Steam client is not needed or wanted. 


Disclaimer: this has been tested only on the following games (my configs are included):
1. Witcher 2 
2. Sid Meier's Pirates! 
3. Disco Elysium
           
I've no clue if it will work for other games, but there's a chance.
PS: If someone uses this ever: please let me know what happened
        

What you need to run this:
1. Asahi NixOS
2. muvm
3. steam-asahi
4. nix-ld switched on: programs.nix-ld.enable = true;
               
              
How to run this w/out the UI:
1. ./add mygame /path/to/game.exe    
give the name and the path to the .exe  
2. you will be asked to add a runner  
pick one that you already have   
or pick "Download one" which will provide you with a list     
3. ./play mygame    
play the game     
4. nano or vim or whatever ~/.config/asahi-launcher/games/mygame.conf   
you will probably need to edit this   
               
              
Good-to-know stuff:
1. do not use steam .exe files   
they need things that I don't have   
2. first run is looong, it might hang on a black screen for a while   
3. if the path contains !, use single quotes or press Tab       
4. VARS is like Steam's launch options, ARGS goes after the .exe    
for example:    
VARS=(DXVK_HUD=fps DXVK_FRAME_RATE=60)    
ARGS=(-windowed)    
5. Roughly how it works:   
config → muvm → umu → ARM64 Proton → game   
or   
config → muvm → x86 Wine → game    
6. pkill -f muvm is the exit command


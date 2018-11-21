Install scripts will be available in the future but for now you'll need to set some stuff up manually. This guide will be updated as support for more boards and programmers are added. 

# Windows
1) Install Java Runtime 8
2) Install Arduino IDE (used for avrdude binary and global config file)
3) Copy avrdude.conf from C:\Program Files (x86)\Arduino\hardware\tools\avr\etc to C:\Program Files (x86)\Arduino\hardware\tools\avr\bin
4) Extract and run flashwerksgui.jar

# macOS and Linux
1) Install Java/OpenJDK 8
2) Install avrdude from homebrew on macOS or from your distro's package manager on Linux
3) Extract and run flashwerks.jar
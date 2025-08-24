You'll use GTK Themes.

yay -S bibata-cursor-theme-bin


env = XCURSOR_THEME,Bibata-Modern-Classic

env = XCURSOR_SIZE,20




If don't go, try this:

exec-once = hyprctl setcursor [THEME] [SIZE]

exec-once = hyprctl setcursor Bibata-Modern-Classic 20

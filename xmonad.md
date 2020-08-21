## xmonad  
  
xmonad is a dynamically tiling X11 window manager  
  
requires:    
```
apt install xmonad policykit-1-gnome xfce4-clipman-plugin xfce4-power-manager xfce4-notifyd volumeicon volumeicon-alsa scrot htop
```  
```
yum install xmonad polkit-gnome xfce4-clipman-plugin xfce4-power-manager xfce4-notifyd volumeicon scrot htop
```  
```
pacman -S xmonad xmonad-contrib polkit-gnome xfce4-clipman-plugin xfce4-notifyd volumeicon scrot htop
```  
  
Automatic install/update:
```
bash -c "$(curl -LSs https://github.com/casjay-dotfiles/rep/raw/master/install.sh)"
```
Manual install:
```
mv -fv "$HOME/.config/zsh" "$HOME/.config/zsh.bak"
git clone https://github.com/casjay-dotfiles/zsh "$HOME/.config/zsh"
ln -sf "$HOME/.config/zsh/.zsh*" "$HOME/"
```
  
  
![Screenshot of my desktop](https://gitlab.com/dwt1/dotfiles/raw/master/.screenshots/dotfiles05.png)
  
# My Keybindings

The MODKEY is set to the Super key (aka the Windows key).

| Keybinding | Action |
| :--- | :--- |
| `ALT + CTRL + Enter` | opens run launcher (dmenu is the run launcher but can be easily changed) |
| `MODKEY + Enter` | opens terminal (termite is the terminal but can be easily changed) |
| `MODKEY + SHIFT + c` | closes window with focus |
| `MODKEY + SHIFT + ESC` | quits xmonad |
| `MODKEY + j` | windows focus down (switches focus between windows in the stack) |
| `MODKEY + k` | windows focus up (switches focus between windows in the stack) |
| `MODKEY + SHIFT + j` | windows swap down (swap windows in the stack) |
| `MODKEY + SHIFT + k` | windows swap up (swap the windows in the stack) |
| `MODKEY + h` | shrink window (decreases window width) |
| `MODKEY + l` | expand window (increases window width) |
| `MODKEY + w` | switches focus to monitor 1 |
| `MODKEY + e` | switches focus to monitor 2 |
| `MODKEY + r` | switches focus to monitor 3 |
  
  
<p align=center>
  <a href="https://wiki.archlinux.org/index.php/Xmonad" target="_blank">xmonad support</a>  |  
  <a href="https://xmonad.org/" target="_blank">xmonad site</a>
</p>  
  

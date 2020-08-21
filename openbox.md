## openbox  
  
Openbox is a highly configurable, next generation window manager  
  
requires:    
```
apt install openbox scrot htop
```  
```
yum install openbox scrot htop
```  
```
pacman -S openbox scrot htop
```  
  
Automatic install/update:
```
bash -c "$(curl -LSs https://github.com/casjay-dotfiles/openbox/raw/master/install.sh)"
```
Manual install:
```
mv -fv "$HOME/.config/openbox" "$HOME/.config/openbox.bak"
git clone https://github.com/casjay-dotfiles/openbox "$HOME/.config/openbox"
```
  
  
<p align=center>
  <a href="https://wiki.archlinux.org/index.php/openbox" target="_blank">openbox wiki</a>  |  
  <a href="http://openbox.org/wiki/Main_Page" target="_blank">openbox site</a>
</p>  
    

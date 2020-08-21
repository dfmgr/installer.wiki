## scripts  
  
my custom scripts  
  
## Automatic install/update

```shell
sudo bash -c "$(curl -LSs https://github.com/casjay-dotfiles/scripts/raw/master/install.sh)" && dotfiles admin scripts
```

## Manual install
  
requires:

```shell
sudo apt install git bash zsh fish python3-pip python3-setuptools net-tools fontconfig jq tf xclip curl wget dialog qalc rsync links html2text dict
```  

```shell
sudo yum install git bash zsh fish python3-pip python3-setuptools net-tools fontconfig jq tinyfugue xclip curl wget dialog qalc dictd
```  

```shell
sudo pacman -S git bash zsh fish python-pip python-setuptools net-tools fontconfig jq xclip curl wget dialog qalculate-gtk
yay -S tinyfugue
```  

```shell
sudo git clone https://github.com/casjay-dotfiles/scripts "/usr/local/share/CasjaysDev/scripts"
```

Manual update:

```shell
sudo git -C /usr/local/share/CasjaysDev/scripts pull
```
  
  
<p align=center>
  <a href="https://github.com/iconmgr" target="_blank">icon packages</a>  |  
  <a href="https://github.com/fontmgr" target="_blank">font packages</a>  |
  <a href="https://github.com/thememgr" target="_blank">theme packages</a>  |
  <a href="https://github.com/pkmgr" target="_blank">pkmgr package lists</a>  
  
</p>  
  
  
<p align=center>
  <a href="https://github.com/casjay-dotfiles/scripts/wiki" target="_blank">scripts wiki</a>  |  
  <a href="https://github.com/casjay-dotfiles/scripts" target="_blank">scripts site</a>
</p>  

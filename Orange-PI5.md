## Настройка
Вентилятор [отсюда](https://github.com/bastilmr/opi5-fan-control)
После установки [WiringPi](#установка)

### nano
```bash
nano ~/.nanorc
  set tabsize 4
  set tabstospaces
```
### zsh
```bash
nano ~/.zshrc
    alias apt4="sudo apt -o Acquire::ForceIPv4=true"
```

### Пользователь
```bash
sudo visudo
    #%sudo  ALL=(ALL:ALL) ALL
    %sudo   ALL = NOPASSWD: ALL
sudo adduser god
sudo usermod -a -G sudo god
exit
#перезайти ssh под god
sudo pkill -9 -u orangepi # убить процессы orangepi
sudo usermod -l bogdan orangepi #переименовать пользователя
sudo usermod -d /home/bogdan -m bogdan #переименовать домашний каталог
exit
#перезайти ssh под bogdan
sudo userdel -r god
passwd #сменить пароль пользователя	
```

### Samba
```bash
sudo apt install samba 
sudo nano /etc/samba/smb.conf
    #======================= Share Definitions =======================`
    [bogdan]
        comment = Shared bogdan home folder
        path = /home/bogdan
        browseable = no
        writeable = Yes
        only guest = no
        create mask = 0777
        directory mask = 0777
        public = no
sudo smbpasswd -a bogdan
sudo systemctl restart smbd.service
```

## Wiring PI (Python)

### Установка
```bash
sudo apt install swig python3-dev python3-setuptools pip
git clone --recursive https://github.com/orangepi-xunlong/wiringOP.git -b next
cd wiringOP
./build clean
./build
```

## iSpy AgentDVR
```bash
mkdir /mnt/ssd/agent
mkdir agent
mkdir agent/config
mkdir agent/commands
docker run -it -p 8090:8090 -p 3478:3478/udp -p 50000-50010:50000-50010/udp \
-v /home/bogdan/agent/config/:/agent/Media/XML/ \
-v /mnt/ssd/agent/:/agent/Media/WebServerRoot/Media/ \
-v /home/bogdan/agent/commands/:/agent/Commands/ \
--name ispyagentdvr doitandbedone/ispyagentdvr
```
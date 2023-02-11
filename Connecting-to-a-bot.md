Note: These notes were made on 16th December 2022, when I was working with Vajra, a SPEC 1 vehicle, later renamed to Vikram (cringe max)
The things discussed here hold in general, not just for vajra; You'll just have to change some variable values, and you'll be all set.
## Connecting to the vehicle

First power the vehicle, and connect your device to its wifi.  

`ssh username@vehicleip`

to get into the vehicle.  

To find the vehicle ip in case it is not already known, go to your browser, and go to 192.168.0.1, the modem address.   
Log in to it. In case the password is not known, reset the modem and use the password on the back of the modem.  
The vehicle will be seen as a connected device inside this.  

Ask someone for the username password authentication to finish sshing into the vehicle.  
Preferably, add your ssh key to authenticate you automatically, since typing the password on every terminal quickly becomes a pain.  
If you've already got an ssh key set up, (which you ought to have, for git) then just do
`ssh-copy-id username@vehicleip`

Just replacing ssh with ssh-copy-id will copy your key to the target system and it will remember you. Thereafter, you can just use ssh and not have to enter a password.

Alternatively, go to ~/.ssh and copy your public key. Paste it inside the ~/.ssh/known_hosts file in the target system. This is exactly what the copy id command does, but in some extreme cases when the copy id command is not able to do the job, use this manual method.

If you have not already set up an ssh key to authenticate yourself, use Github's guidelines to make one. You can use the same key for all purposes, which I recommend, or alternatively, make as many keys as you like.
 
## Copying files

the command scp lets you copy across devices.

`scp filepath destinationfolderpath`

for the paths on a different machine, username@ipaddress:path must be used. Else, it's assumed to be a path on your machine. Do *not* forget the ':'  
To find the ip address of your laptop, use
`hostname -I`

## Accessing Vajra's ROS Network from your laptop:

This lets you access the rostopics published on the vehicle, from your laptop. It allows you to run more complex processing from the topics, on your machine, and then publish to those very topics without taxing the vehicle's processor. This is especially great for visualisations, and if elec still uses a puny RPi.

### On Vajra

`export ROS_HOSTAME=<Vajra_ip>;`

Add this command to the .shellrc on the vehicle if it isn't already there:  
`export ROS_HOSTAME=<Bot_ip>;roscore`

### On Laptop

`export ROS_HOSTAME=<Laptop_ip>; export ROS_MASTER_URI=http://<Vajra_ip>:11311;`

preferably, add this as an alias to your laptop's .shellrc as mentioned at the start.

## IDE on vajra

The vehicles we use have limited storage and processing capabilities. Because of this, any editing is typically done on a command line editor, and complicated ROS nodes are run on the laptop. However, editing without an IDE can be a pain. I started to edit on my PC and scp it. There's a much better way to do this.  

Run   
`sshfs username@vehicleip:path destinationpath`  

Make a mount folder, and keep that as your destination. The path on the vehicle can be a workspace you're using. This command mounts the target folder as a folder on your computer without copying anything. It lets you access the vehicle as though it were a folder on your machine. Opening the IDE's project on the mount folder let's you seamlessly use any IDE directly on the vehicle's files.

alias/make a shell function out of this to get started faster as mentioned at the top.
In that shell function, I've made a mount folder in ~/rpi. You must not open mnt with the ide, since that will create .idea files on the vehicle. (inside the mnt folder)  
The very reason I've made two dummy folders, rpi and mnt, is because I'll open rpi as the project, and the entire mount will be my project with no issues.  
Don't mount the entire rpi inside the mnt, typically doesn't go too well, given pycharm will try to index everything. 


## Awesome Aliases
```
#ssh into the vehicle
alias bot_ssh="ssh ${BOT_UNAME}@${BOT_IP}"

#access the vehicle's ROS network as a host device
alias bot_ros="export ROS_HOSTAME=$(hostname -I | cut -d ' ' f 1); export ROS_MASTER_URI=http://${BOT_IP}:11311;"  

#mounts the path passed as an argument to ~/rpi/mnt
bot_mount(){
	sshfs ${BOT_UNAME}@${BOT_IP}:$1 ~/rpi/mnt  
}
```
These were my old aliases. One very important note: people around here seem to use $(hostname -I | head -c -2 -) all the time to get the hostname.
Please stop. Here is what it's try to do: Say the IP is 192.168.0.4, where the last number is 1 digit, instead of 3 digits, then there are 2 blank spaces given by the hostname command. TO cut those off, the last 2 characters (-c) are being discarded by the head command.
Madness.
Not only is it possible that the last number has more than 1 digit, it may happen that hostname -I returns several space separated addresses. That's why I've cut it as space delimited data (-d) and took the first field (-f)
I've already spent an hour debugging things and found this piece of crap as the issue. Kindly do not suffer the same fate.

That aside, I was connecting to so many different things I got fed up and made shell functions for these jobs:

```
#ssh into the vehicle.
ssh_into(){
	case $1 in
	bolt_rpi)
	BOT_UNAME=abhiyaan2; BOT_IP=192.168.0.4  
	;;
	cu)
	BOT_UNAME=bolt; BOT_IP=192.168.0.100  
	;;
	vajra)
	BOT_UNAME=ubuntu; BOT_IP=192.168.0.100  
	;;
	*)
	echo 'Invalid target.'		
	;;		
	esac
	echo "sshing into ${BOT_UNAME}@${BOT_IP}"
	ssh ${BOT_UNAME}@${BOT_IP}
}

#access the vehicle's ROS network as a host device
ros_master(){
	case $1 in
	bolt_rpi)
	MASTER_IP=192.168.0.4  
	;;
	cu)
	MASTER_IP=192.168.0.100  
	;;
	vajra)
	MASTER_IP=192.168.0.100  
	;;
	*)
	echo 'Invalid target.'		
	return;
	;;
	esac
	
	export ROS_HOSTAME=$(hostname -I | cut -d ' ' -f 1); 
	
	echo "Connecting to ROS Master at ${MASTER_IP}"
	export ROS_MASTER_URI=http://${MASTER_IP}:11311  
}

#mounts the path passed as an argument to ~/rpi/mnt
bot_mount(){
	case $1 in
	bolt_rpi)
	BOT_UNAME=abhiyaan2; BOT_IP=192.168.0.4  
	;;
	cu)
	BOT_UNAME=bolt; BOT_IP=192.168.0.100  
	;;
	vajra)
	BOT_UNAME=ubuntu; BOT_IP=192.168.0.100  
	;;
	*)
	echo 'Invalid target.'		
	return;
	;;		
	esac
	echo "mount ${BOT_UNAME}@${BOT_IP}"

	sshfs ${BOT_UNAME}@${BOT_IP}:$2 ~/rpi/mnt  
}
```

## Time issues

Another important thing: when we unplug vajra's battery, its clock stops ticking.  
So when we catkin_make it much later, the command says that the files it's trying to build are from the future and it refuses to build anything.  

We need to sync the time to the net by connecting LAN to vajra, approving netaccess and doing  

`timedatectl set-ntp true`  
`systemctl restart systemd-timesyncd`

This is kind of a pain, would be awesome if someone can come up with a workaround for this. 
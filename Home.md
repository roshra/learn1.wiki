# Install kubernetes on raspberry pi 4 

## Add String to `/boot/firmware/cmdline.txt`
`sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/bkpofcmdline.txt`
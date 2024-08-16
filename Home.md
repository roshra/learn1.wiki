![image](https://github.com/user-attachments/assets/519923cd-e1b7-47fa-a797-f527db7171d5)

# Install kubernetes on raspberry pi 4 

## Add String to `/boot/firmware/cmdline.txt` on All Nodes
`sudo ssh rosh@192.168.0.192 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt"`

`sudo ssh rosh@192.168.0.193 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt"`

`sudo ssh rosh@192.168.0.194 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt"`

`sudo ssh rosh@192.168.0.195 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt"`


## 


## Reference
https://everythingdevops.dev/step-by-step-guide-creating-a-kubernetes-cluster-on-raspberry-pi-5-with-k3s/
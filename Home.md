![image](https://github.com/user-attachments/assets/519923cd-e1b7-47fa-a797-f527db7171d5)

# Install kubernetes on raspberry pi 4 

## Add String to `/boot/firmware/cmdline.txt`
`sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/bkpofcmdline.txt`


## Reference
https://everythingdevops.dev/step-by-step-guide-creating-a-kubernetes-cluster-on-raspberry-pi-5-with-k3s/
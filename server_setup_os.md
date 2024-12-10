# Setup Ubuntu Desktop base system 

## Download image 

Download the latest image for the desktop version of Ubuntu from the official website:  

[[https://ubuntu.com/download/desktop|https://ubuntu.com/download/desktop]]

## Upload the image to the Proxmox Cluster

<img src="https://github.com/user-attachments/assets/d5faa96d-d3fb-4480-95ae-7535f0199f26" width="600"/>

## Create a VM based on this image 

Name the VM OpenIot

<img src="https://github.com/user-attachments/assets/615b5592-359a-414f-a5b5-2f7f3c8c1af2" width="600"/>

Select the image uploaded above

<img src="https://github.com/user-attachments/assets/7bc1a1f9-c9e5-4fe3-b43a-be80a2933ea8" width="600"/>

No changes needed here 

<img src="https://github.com/user-attachments/assets/ec14c7ea-ad36-48a0-8361-5c1b18faef55" width="600"/>

Create the system disk (100GB)

<img src="https://github.com/user-attachments/assets/f7c43aec-2bf7-4f0a-9ce6-db49f3fd52b8" width="600"/>

1 CPU with 4 cores

<img src="https://github.com/user-attachments/assets/e9b75551-8bc6-45bb-b667-4eeaa287b337" width="600"/>

4 GB Memory balooning to 16GB

<img src="https://github.com/user-attachments/assets/81cc57a8-f471-4ee8-8fb2-8dc56f6983bc" width="600"/>

Add primary network. The DMZ adapter will be added later 

<img src="https://github.com/user-attachments/assets/18f8741f-d426-4eb0-bb1e-086b21a35722" width="600"/>

vmbr103 is the 103 VLAN in my network

Confirm 

<img src="https://github.com/user-attachments/assets/05ca2673-15cd-4c11-9375-7ccb79775730" width="600"/>

Add Network Adapter for DMZ 

<img src="https://github.com/user-attachments/assets/d1a8c05d-27ef-4543-b9d0-03b484096c1f" width="600"/>

<img src="https://github.com/user-attachments/assets/a69f32af-4723-48a6-921d-25e0e6d7dd23" width="600"/>

Make sure the VM is started if the Cluster comes up 

<img src="https://github.com/user-attachments/assets/6ef6e658-8592-40f9-a200-5e3ccddc0c44" width="600"/>

<br>

<img src="https://github.com/user-attachments/assets/b48cba3b-ea40-4bfe-80a5-cc567c038078"/>

--- 
| [[↑ Server Setup Main Page|serversetup]] | [[Next Page (Install Ubuntu 24.04 LTS Desktop) →|server_setup_desktop]] |






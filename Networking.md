## First Time Setup
### Setup Networking Bridge for VMs
<img width="1499" alt="Screen Shot 2022-11-13 at 3 12 15 PM" src="https://user-images.githubusercontent.com/34951520/211112619-8d0c9f1e-7da6-4e41-a5a3-b53a121c5b9b.png">
<img width="1499" alt="Screen Shot 2022-11-13 at 3 12 58 PM" src="https://user-images.githubusercontent.com/34951520/211112628-47c3bc12-0693-4f3f-9f49-f760a3536940.png">

* Go to Networking
* Click Add bridge

<img width="1499" alt="Screen Shot 2022-11-13 at 3 14 04 PM" src="https://user-images.githubusercontent.com/34951520/211112803-cd5f2cb5-042c-4503-b941-b970aa74b793.png">

* Select the network adapter that’s active
* Click Apply
* Wait for it to work

### Setup Networking Bridge for Home Assistant

<img width="832" height="532" alt="Screenshot 2026-04-13 at 1 03 42 PM" src="https://github.com/user-attachments/assets/cb2be028-ff6f-43be-ac6a-740ee0e4fb70" />

* Go to Networking
* Click Add bridge
* Name it br-hass
* Do not select a network adapter
* Click Apply

<img width="978" height="341" alt="Screenshot 2026-04-13 at 1 04 00 PM" src="https://github.com/user-attachments/assets/67203f62-a7c8-41d9-bf2a-fc8a2de41089" />

* Find in list of interfaces 
* Click into it
* Click edit next to ipv4

<img width="844" height="528" alt="Screenshot 2026-04-13 at 1 04 10 PM" src="https://github.com/user-attachments/assets/a6817490-6550-4b6a-81dd-6cb782202c9c" />

* Set the address and the prefix
* Click Apply
* Click edit next to ipv6
* Set to disabled
* Click Apply
* Verify it looks like

<img width="965" height="325" alt="Screenshot 2026-04-13 at 1 10 12 PM" src="https://github.com/user-attachments/assets/0555dba5-2777-43af-b554-b4e94b5d9115" />



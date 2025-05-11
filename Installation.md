When connecting the device to a windows PC, the CDC NCM driver might not be loaded automatically. To load it, you would need administrator access on the PC and will have to follow the following steps:  

1. Plug in the device, into 1 usb port plus an additional port for power if necessary. 3 new devices should be added - HID Keyboard device, CDC NCM device and a Portable (Mass Storage) Device. 

![Ss1](https://github.com/user-attachments/assets/f4b6d8cf-c2f3-4249-aef8-1b2eb53a5298)

2. Click 'Change settings' to enter into administrator mode and go to the 'Driver' tab.

![Ss2](https://github.com/user-attachments/assets/70b6c625-2963-4aa0-a948-f8655a972629)

3. Click on the update driver button

![Ss3](https://github.com/user-attachments/assets/3b4842eb-f865-481d-9b9b-fc4fdcc52507)

4. Select 'Browse my computer for drivers'

![Ss4](https://github.com/user-attachments/assets/2edb6e74-dd7a-4737-9900-aa32a3941b7d)

5. Select the button to select from a list of available drivers

![Ss5](https://github.com/user-attachments/assets/ba743470-b4a7-42de-afc5-12ee3a8cebdc)

6. Proceed to add a new network adapter driver

![Ss6](https://github.com/user-attachments/assets/feb06054-545c-48f1-b731-6df635105b8c)

7. Select 'Microsoft' as the manufacturer and then 'UsbNcm Host Driver'

![Ss7](https://github.com/user-attachments/assets/a7a6743a-4095-4676-976e-1e9b6a70fd0b)

8. The driver should have been installed successfully

![Ss8](https://github.com/user-attachments/assets/f7565568-59d7-4e2b-b751-bc2cdde650d6)

9. In the device manager window, you should see the new NCM device under the network adapter element

![Ss9](https://github.com/user-attachments/assets/d941a67b-146f-414c-ba2d-a647ed61dfa8)

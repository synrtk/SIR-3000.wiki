# Ch1. Start SIR-3000 web app

## 1. Install SynIP

&emsp;&emsp; Install SynIP by installer

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/13b24341-a898-4119-b832-602f72877b6e)

&emsp;&emsp; All installation steps must be allowed without any changes.

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/f5bfcbfb-97ef-4bee-bfad-78972dfe6a95)

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/0a0c9f8a-c4f7-43cd-b583-ed05104e07e6)

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/5458426e-4dbb-4159-8578-3816c1f1764f)

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/bb9031e5-283b-47f8-a3b0-11fc234d4fe0)

&emsp;&emsp; ![image](https://github.com/synrtk/SIR-3000/assets/149472847/21e6e193-129f-451c-af50-3d14abaa7173)

## 2. verify IP and Open setting window

&emsp;&emsp; In synIP app, you can get IP by 'GetIP' button with selected port and baudrate(default: 115200).<br>&emsp;&emsp; Then, 'Web' button will be able to open setting window

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/2ef09bb0-9194-4e95-ace5-064b54e17a7f)

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/154b8c42-99cd-4055-bb0a-0076da532ccf)

&emsp;&emsp; If you changed the Uart's baudrate in setting window afterwards, you should look up the IP with changed baudrate.

# Ch2. Use SIR-3000 setting web

## 1. login

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/abe0abd0-8d56-4820-913e-4c55fd0996ca" width="650" height="400" />

&emsp;&emsp; Default ID/Password: admin/admin

&emsp;&emsp; After logging in by default ID, you can change the password in User panel

## 2. Status panel

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/31a16eff-8d59-46ad-a065-cfca490a819e" width="650" height="400" />

&emsp;&emsp; > Status description

> |information|description|values|
> |-|-|-|
> |GNSS Fix|fix status of base and rover|no fix<br>3D-fix<br>DGNSS<br>2D-fix<br>RTK-fix<br>RTK-float<br>|
> |Position|Location information in LLA(H)||
> |Status|RTCM message reception status<br>NMEA message generation status|good: blinking|
> |Network|nerwork connection status||

## 3. Setting panel
&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/063ccffc-a8e5-4827-a07c-49845325f71c" width="650" height="400" />

### 1. Network
&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/eef3e933-1fab-42e4-b143-70ca057a573c" width="650" height="400" />

#### &emsp; Select Interface

&emsp;&emsp; The currently connected interface is displayed on the Connected tab<br>&emsp;&emsp; and the available interface is displayed on the active tab.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/a82b021c-bcc1-4a52-b5e1-e99f9d7692a2)

&emsp;&emsp; After selecting new interface shown in Active, you can change connected interface by pressing the apply button.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/53179787-dccf-44c0-b2cd-455abad7da4e)

#### &emsp; Using static-IP

&emsp;&emsp; You can use the Static-IP, by turning on the toggle button, specifying Interface, address, Gateway

&emsp;&emsp; and pushing the apply button.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/192fdc2a-4728-4ac9-b436-6477563a8772)

&emsp;&emsp; After that, It's going to be log out. You should re-login by new IP.

#### &emsp; Wi-Fi setting

&emsp;&emsp; When you activate the Wi-Fi toggle button, a list of connectable APs appears.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/52d28609-56a4-47bc-8d7a-78a941558440)

&emsp;&emsp; You can connect by clicking on an AP from the list

&emsp;&emsp; If the connection is successful,<br> &emsp;&emsp; the active tab displays the wireless LAN interface and the Wi-Fi connected tab shows the connected AP 

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/021ebb46-65bf-43fc-bba0-cfb0310d43e1)

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/033f74a6-b974-4baa-a98a-995fded87e20)

&emsp;&emsp; Refresh Icon![image](https://github.com/synrtk/SIR-3000/assets/149472847/cfde342c-50a5-4811-bfc2-e2ae5df8da62) can renew the connectable APs

&emsp;&emsp; Gear Icon![image](https://github.com/synrtk/SIR-3000/assets/149472847/ad58cb07-abb1-494e-8fde-ad7d2698e213) can change the saved password of the AP

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/15562f6d-cfbd-4ef4-8222-6b5874634bdd)

&emsp;&emsp; Disabling the Wi-Fi toggle button can disable the wireless LAN interface.<br>&emsp;&emsp; After that, UI will be stop and need refresh.

---

### 2. GNSS

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/666a8dab-1e70-4753-8b57-047d44aff3ec" width="650" height="400" />

&emsp;&emsp; You can select the type of NMEA message you want to send out.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/181ea71e-5f98-44d4-a1e4-a4ac434c75e4)

---

### 3. Output

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/f0a1252d-5114-42f9-9af9-df0d0b8d30b7" width="650" height="400" />

&emsp;&emsp; You can set up and select the network to send out the NMEA message.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/4d400533-3419-48eb-89ff-ceea20cc122c)

---

### 4. NTRIP

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/534ab746-0ee5-4d08-8f8d-a5293495fad6" width="650" height="400" />

&emsp;&emsp; You can set up an NTRIP server to receive RTCM.

&emsp;&emsp; Mount Point can be connected by first connecting to the NTRIP server and then selecting it from the list.

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/77ba2abe-8f99-47c5-8643-565578a2cb70" width="650" height="400" />

---

### 5. Update

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/71c69699-fb33-4cb2-81bf-9875d471aa76" width="650" height="400" />

&emsp;&emsp; You can update the firmware of your device.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/d0e68169-c62d-4d67-bfcd-cad06170c31a)

---

### 6. logging

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/1ce9f8ef-3fb4-40b0-a5fb-1e074ff50d46" width="650" height="400" />

&emsp;&emsp; You can verify that the NMEA message is being generated well by turning on the toggle button.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/f4717fed-5ad0-42b9-b67f-b706a62b5b55)

---

### 7. User

&emsp;&emsp; <img src="https://github.com/synrtk/SIR-3000/assets/149472847/acf2c983-3620-49cd-9ccb-9cbc468603bf" width="650" height="400" />

&emsp;&emsp; You can change the password.<br>&emsp;&emsp; The password must be no less than 8 digits and no more than 15 digits, including letters, numbers, and special characters.<br>&emsp;&emsp; And can be changed to the initial password.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/2c9f853b-5578-4d62-900d-51907162e0c5)
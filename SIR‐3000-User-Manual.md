# How to run SIR-3000 web UI

## 1. Install SynIP

Install SynIP by installer

![image](https://github.com/synrtk/SIR-3000/assets/149472847/13b24341-a898-4119-b832-602f72877b6e)

All installation steps must be allowed without any changes.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/f5bfcbfb-97ef-4bee-bfad-78972dfe6a95)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/0a0c9f8a-c4f7-43cd-b583-ed05104e07e6)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/5458426e-4dbb-4159-8578-3816c1f1764f)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/bb9031e5-283b-47f8-a3b0-11fc234d4fe0)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/21e6e193-129f-451c-af50-3d14abaa7173)

## 2. Run SynIP and Open Web UI

### step1: Run SynIP

![image](https://github.com/synrtk/SIR-3000/assets/149472847/2ef09bb0-9194-4e95-ace5-064b54e17a7f)

### step2: get IP

you can get IP by 'GetIP' button with selected port and baudrate(default: 115200)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/d07ca453-eb95-490e-ba55-4140e469edf4)

### step3: Open Web UI

'Web' button can open Web UI

![image](https://github.com/synrtk/SIR-3000/assets/149472847/7dd2c96d-9699-445c-ab44-f19c599d959f)

If you changed the Uart's baudrate in Web UI afterwards, you should find the IP with changed baudrate next time.

# How to use SIR-3000 Web UI

## 1. login

Default ID/Password: admin/admin

After logging in by default ID, you can change the password in User panel

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/d595b0d9-1f69-411d-b6ac-ddb194df173c" width="60%" height="60%" />

## 2. Status panel

![image](https://github.com/synrtk/SIR-3000/assets/149472847/4dbd8615-9b2d-4c30-a0e8-a22d9468aa34)
<img src="https://github.com/synrtk/SIR-3000/assets/149472847/4dbd8615-9b2d-4c30-a0e8-a22d9468aa34" width="100%" height="100%" />

details
|field|description|values|
|-|-|-|
|GNSS Fix|fix status of base and rover|no fix<br>3D-fix<br>DGNSS<br>2D-fix<br>RTK-fix<br>RTK-float<br>|
|Position|location information of rover||
|Status|RTCM and NMEA message reception status|blinking: recieving|
|Network|network connection status||

## 3. Setting panel

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/694d25c7-dc2b-4ab4-ab73-cbeab603c38d" width="100%" height="100%" />

### 3.1 Network

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/04f5104e-08aa-4404-a6ca-58324a4ef88d" width="100%" height="100%" />

#### 3.1.1 How to change Interface

The currently connected interface is displayed on the Connected tab<br>and the available interface is displayed on the active tab.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/b36c41be-e4dc-4ebb-b640-358025bf42ba)

After selecting new interface shown in Active, you can change connected interface by pressing the apply button.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/106a14ea-487e-4ee4-aa3d-bea74fbaf9c6)

#### 3.1.2 How to Use static-IP

You can use the Static-IP, by turning on the toggle button, specifying Interface, address, Gateway

and pushing the apply button.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/87cdff29-f36b-4cb2-a128-6d37d0a654b6)

After that, It's going to be log out. You should re-login by new IP.

#### 3.1.3 How to Use Wi-Fi

When you activate the Wi-Fi toggle button, a list of connectable APs appears.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/68c960c7-7350-4b87-a41e-b4f2d71c7a27)

You can connect by clicking on an AP from the list

If the connection is successful,<br>the active tab displays the wireless LAN interface and the Wi-Fi connected tab shows the connected AP 

![image](https://github.com/synrtk/SIR-3000/assets/149472847/981e2ad3-6ddc-41e4-9017-26a1b5c6adbc)

![image](https://github.com/synrtk/SIR-3000/assets/149472847/a382be45-8522-4960-ae10-4c9f151ae1f8)

Refresh Icon![image](https://github.com/synrtk/SIR-3000/assets/149472847/cfde342c-50a5-4811-bfc2-e2ae5df8da62) can renew the connectable APs

Gear Icon![image](https://github.com/synrtk/SIR-3000/assets/149472847/ad58cb07-abb1-494e-8fde-ad7d2698e213) can change the saved password of the AP

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/15562f6d-cfbd-4ef4-8222-6b5874634bdd)

Disabling the Wi-Fi toggle button can disable the wireless LAN interface.<br>After that, UI will be stop and need to be refresh.

---

### 3.2 GNSS

You can select the type of NMEA message you want to send out.

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/de7ef600-035d-4010-ad73-05499e53efff" width="100%" height="100%" />

---

### 3.3 Output

You can set up and select the network to send out the NMEA message.

[<img src="https://github.com/synrtk/SIR-3000/assets/149472847/aec147e7-f5f3-4ccd-adb1-35692addeb79" width="100%" height="100%" />](https://github.com/synrtk/SIR-3000/assets/149472847/aec147e7-f5f3-4ccd-adb1-35692addeb79)

---

### 3.4 NTRIP

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/6153540f-e5b5-4342-9fbf-dd51cb3cda0a" width="100%" height="100%" />

#### 3.4.1 Step1: connect NTRIP Server

put You can set up an NTRIP server to receive RTCM.

![image](https://github.com/synrtk/SIR-3000/assets/149472847/33527350-708c-42b0-8f4b-4ad933ad3b35)

#### 3.4.2 Step2: get Mount Point

Mount Point can be connected by selecting it from the list.

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/c0d5bc9d-1360-4c58-9688-488c294e1f6f" width="100%" height="100%" />

---

### 3.5 Update

You can update the firmware to latest version.

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/d677596a-6ae0-4c20-893e-d51d9bd24b38" width="100%" height="100%" />

---

### 3.6 logging

You can check the NMEA messages.

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/96c1d3db-8f39-4efb-b742-38221a4f9bb0" width="100%" height="100%" />

---

### 3.7 User

You can change the password.

<img src="https://github.com/synrtk/SIR-3000/assets/149472847/47f53073-3f7f-4933-919a-6e03564e5f13" width="100%" height="100%" />

password regulation
* 15 > length > 8
* must contain letters, numbers, special characters
* default password 'admin' available
# 1. verify IP and Open setting window

&emsp;&emsp; In synIP app, you can get IP by 'GetIP' button with selected port and baudrate(default: 115200). 

&emsp;&emsp; Then, 'Web' button will be able to open setting window

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/2ef09bb0-9194-4e95-ace5-064b54e17a7f)

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/ba5569a7-3f79-45b8-814c-360e5979b847)

&emsp;&emsp; If you changed the Uart's baudrate in setting window afterwards, you should look up the IP with changed baudrate.

# 2. Login
&emsp; Default ID/Password: admin/admin

&emsp; After logging in by default ID, you can change the password in User panel

# 3. Network Setting

## &ensp; Select Interface

&emsp;&emsp; The currently connected interface is displayed on the Connected tab<br>&emsp;&emsp; and the available interface is displayed on the active tab.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/a82b021c-bcc1-4a52-b5e1-e99f9d7692a2)

&emsp;&emsp; After selecting new interface shown in Active, you can change connected interface by pressing the apply button.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/53179787-dccf-44c0-b2cd-455abad7da4e)

## &ensp; Using static-IP

&emsp;&emsp; You can use the Static-IP, by turning on the toggle button, specifying Interface, address, Gateway<br>&emsp;&emsp; and pushing the apply button.

&emsp;&emsp; After that, It's going to be log out. You should re-login by new IP.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/192fdc2a-4728-4ac9-b436-6477563a8772)


## &ensp; Wi-Fi setting

&emsp;&emsp; When you activate the Wi-Fi toggle button, a list of connectable APs appears.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/52d28609-56a4-47bc-8d7a-78a941558440)

&emsp;&emsp; You can connect by clicking on an AP from the list

&emsp;&emsp; If the connection is successful,<br> &emsp;&emsp; the active tab displays the wireless LAN interface and the Wi-Fi connected tab shows the connected AP 

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/3fc249d5-72e6-476d-8798-0f48a7a35058)

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/f3f26ba8-f125-43d1-961d-7de1c0c349d2)

&emsp;&emsp;새로고침 아이콘을 클릭하면 현재 연결 가능한 AP 목록을 갱신할 수 있습니다.

&emsp;&emsp;AP의 톱니바퀴 아이콘을 클릭하면 해당AP의 저장된 비밀번호를 변경할 수 있습니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/15562f6d-cfbd-4ef4-8222-6b5874634bdd)

&emsp;&emsp;와이파이 토글버튼을 비활성화 하면 무선랜 interface를 비활성화할 수 있습니다 

&emsp;&emsp;이후 UI가 정지되며 새로고침이 필요합니다.

# 4. GNSS

&emsp;&emsp;송출하고자 하는 nmea 메세지 형태를 선택하고 apply로 설정할 수 있습니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/181ea71e-5f98-44d4-a1e4-a4ac434c75e4)

# 5. Output

&emsp;&emsp;NMEA 메세지를 송출할 통신 방식을 선택하고 설정할 수 있습니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/4d400533-3419-48eb-89ff-ceea20cc122c)

# 6. NTRIP

&emsp;&emsp;보정정보를 받기 위한 NTRIP server를 설정할 수 있습니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/759a8baa-76d4-48c7-990f-989d177bbea2)

&emsp;&emsp; Mount Point는 NTRIP서버에 먼저 연결한 이후 목록에서 선택하여 연결할 수 있습니다.


# 7. Update

&emsp;&emsp;sir3000의 펌웨어를 업데이트 할 수 있습니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/d3f94a7b-c5e1-4f17-90d5-fab863560121)

# 8. User

&emsp;&emsp;비밀번호를 변경할 수 있습니다.

&emsp;&emsp;비밀번호는 문자, 숫자, 특수문자를 포함한 8자리 이상 15자리 미만이어야하며

&emsp;&emsp;초기 비밀번호로는 변경 가능합니다.

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/2c9f853b-5578-4d62-900d-51907162e0c5)


# 9. logging

&emsp;&emsp;토글버튼을 활성화 하여 NMEA 메세지가 잘 생성되고 있는지 확인할 수 있습니다. 

&emsp;&emsp;![image](https://github.com/synrtk/SIR-3000/assets/149472847/f4717fed-5ad0-42b9-b67f-b706a62b5b55)

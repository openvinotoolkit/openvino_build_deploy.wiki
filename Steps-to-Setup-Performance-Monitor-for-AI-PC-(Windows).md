Learn how to use the Performance Monitor to measure power consumption and additional performance statistics on your AI PC (Windows OS) in this guide.

# Installation of Performance Monitor in Windows 
1. Download and unpack pcm-all.zip from https://ci.appveyor.com/project/opcm/pcm (click on Image: Visual Studio 2019, then Artifacts and pcm-all.zip)
2. Download the free RealTemp utility package from http://www.techpowerup.com/realtemp/ or any other free utility that uses the open-source WinRing0 driver 
3. Copy `WinRing0.dll`, `WinRing0.sys`, `WinRing0x64.dll`, `WinRing0x64.sys` files from there into the PCM.exe binary location, into the PCM-Service.exe location and into `c:\windows\system32`
4. Run the PCM.exe tool from command line (admin)
5. Execute `"PCM-Service.exe" -Install` from this directory (admin)
6. Execute `net start pcmservice` (admin)
7. Start Performance Monitor in Windows (Note: Need to find "Performance Monitor" in your own language if your OS is not in English )

![image](https://github.com/user-attachments/assets/9538d43c-d313-4e77-bc72-b8aaf68b9b01)

8. Click “+” and select PCM Socket Counter

![image](https://github.com/user-attachments/assets/73645e1d-69b6-49b8-9546-9ef32e7ada46)

9. Select Package/Socket Consumed Energy and total and it to “Added counter”
 
![image](https://github.com/user-attachments/assets/9f03fd5e-4d33-4e83-9999-e6ad7773bfe5)

10. You can monitor power consumption now
![image](https://github.com/user-attachments/assets/4c27f5c7-cbcf-4323-8f4e-fe34b6221d06)
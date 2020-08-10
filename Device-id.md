## What is DeviceId
DeviceId is a unique identifier on the Android OS for each application.
It is necessary in order to log in. How to get DeviceId read on.
## How to get device id
To get Device Id you can find it on the Internet or follow the instructions.
### Requirements
> * Smarphone on [Android OS](https://www.android.com/) (or any [emulator](https://www.androidauthority.com/best-android-emulators-for-pc-655308/))
> * [Root](https://www.androidcentral.com/root)
> * [HttpCanary](https://play.google.com/store/apps/details?id=com.guoshi.httpcanary&hl=en_US)
### Instruction
1. Grant superuser rights to the HttpCanary
2. Install HttpCanary root certificate (Settings->HttpCanary Root CA Settings->Install)
3. Log out from your account in Aminoapps
4. Press login with mail and enter your login data **Important! Don't press the submit button!**
5. Switch to HttpCanary and press 'start capture' floating button 
6. Switch to Aminoapps and press log in button
7. Switch to HttpCanary and stop capture
8. Find package with addres `https://service.narvii.com/api/v1/g/s/device` and open it
9. Open request tab and get your [DeviceId](https://github.com/ParadiseFallen/AminoappsREAPI/wiki/Device-id)

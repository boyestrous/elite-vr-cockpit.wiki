There are 3 different sets of bindings that are used to make Elite VR Cockpit function.

1. Elite Dangerous bindings (the actual game controls)
2. Steam VR Bindings
3. VJoy

## Elite Dangerous bindings

**Location:** %Appdata%\Local\Frontier Developments\Elite Dangerous\Options\Bindings\Custom.4.0.binds
_Note:_ Elite Dangerous may let you rename a set of bindings. If the filename is not Custom.X.0.binds (X = 3 or 4), it will not be found.


This XML file is updated by the game when you choose bindings through the in-game menu. You can also edit it manually through any text editor (not recommended). The critical bindings are listed in the Getting Started guide.

Each control (typically) takes a format similar to:  
`<ThrottleAxis>`    
     `      <Binding Device="vJoy" DeviceIndex="0" Key="Joy_ZAxis" />`    
     `      <Inverted Value="0" />`    
     `      <Deadzone Value="0.00000000" />`    
`</ThrottleAxis>`    

## Steam VR Bindings
These bindings allow your VR controllers to pass information to Steam and then through to the game. 

These bindings are not automatically replaced with new releases of EVRC, you should not need to edit the configuration of these bindings, but some historical problems have been solved by using the EVRC defaults.

### Steps to Find your Steam VR Bindings
_You can do this from within your headset, but it's easier on your computer_

1. Open Steam VR (your headset must be connected, typically) > Click **Settings** from the Dropdown Menu  
![SteamVR_Settings](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/57e4ac15-c3d4-422e-806d-815ecc18ea35)

2. Click Controllers > "Show Binding UI"  
![SteamVR_Show Binding UI](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/5740a4e8-91be-4361-81ff-cda9fc328ca8)

3. Choose Elite VR Cockpit (_NOT_ Elite Dangerous)  
![SteamVR_ControllerBindings](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/e14cc592-407e-4957-8a2a-ffde6ca14387)

4. You might see nothing at first. You will need to click on the "Gamepad" underneath "Current Controller" to select your actual controller  
![SteamVR_Bindings_Gamepad_Original](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/ac0b341f-cd86-4415-a7d8-20a014e5f668)

5. I'm playing with Oculus Quest 2, so I'll pick that from the dropdown  
![SteamVR_Bindings_ChangeToOculus](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/decfd457-2704-4a5d-a00a-5148e70b91b5)

6. You should now see a list of Bindings. The default that ships with EVRC is shown in the picture below. You can also see several listed in the "Personal" section. Most people won't have anything there and those do not need to be saved for any reason.  
![SteamVR_Bindings_CurrentAndSaved](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/7a0718a4-7abe-465d-bbd8-c8a2ebdc5964)

7. Click "Edit" on the Current Binding to see how the controls are configured for your controller. There are multiple tabs across the top for the different cockpit modes. _Note: the tab names don't 100% align with in-game cockpit modes_  

**CockpitMode example (for main ship, fighters, and SRV) **  
_Confusingly...the **Black tab is the active tab** in this picture, Yellow tabs indicate something else..._  
![SteamVR_Bindings_CockpitMode](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/1ea03c17-3798-4a94-8240-06a586eb001c)


**FSS Mode example (for most map views including FSS, Galaxy Map, System Map)**    
_Confusingly...the **Black tab is the active tab** in this picture, Yellow tabs indicate something else..._  
![SteamVR_Bindings_FSSMode](https://github.com/boyestrous/elite-vr-cockpit/assets/13008046/1f450365-b273-420f-8b41-38152d4b02ca)




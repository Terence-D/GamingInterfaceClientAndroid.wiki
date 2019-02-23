# Elite Dangerous
Target name for Server:  **Elite - Dangerous (CLIENT)**

# Star Citizen
Target name for Server:  **Star Citizen**
## Sample Screens
-  [10.5 Inch Tablet](https://github.com/Terence-D/GamingInterfaceClientAndroid/releases/download/2.0/GIC-10.5.Tablet.zip)
-  [8 Inch Tablet](https://github.com/Terence-D/GamingInterfaceClientAndroid/releases/download/2.0/GIC-8.0.Tablet.zip)
-  [5 Inch Phone](https://github.com/Terence-D/GamingInterfaceClientAndroid/releases/download/2.0/GIC-Phone.5.Inch.zip)
## Notes
### Specific Command Recommendations
* **QT / Landing Gear** - make 2 controls for each, one Switch, one Button
* **Flight Ready, Power, Engines, Weapons, Shields** - These should be Switches, not Buttons.  

### Landing Gear / QT Drive
You'll need to have separate buttons for Landing Gear ("Switch" type control) and Auto Landing ("Button" type control).  Same with QT Spin up and Quantum Jumping.  There's an issue between how my app works and Star Citizen.  The short of it is, I had to make Switch and Buttons work differently or the 3rd party library I'm using for keyboards would crash if multiple commands were sent at once.  Switches are more precise, but you can't hold down, while Buttons are less precise, but allow you to hold it down.  I plan on enabling Buttons to optionally work like Switches in a future release.  See the Commands page for more details.
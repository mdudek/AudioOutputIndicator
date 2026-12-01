# Audio Output Indicator #

### You can easily check if laptop audio is connected to your bluetooth headphones or default speakers ###


- .NET 10 Windows Forms application
- Displays icon of current audio device in tray
- Notify user about audio device change

## Build

Install the .NET 10 SDK, then run:

```powershell
dotnet build AudioOutputIndicator.sln --configuration Release
```

The solution builds the application and creates the x64 MSI at
`WixInstaller/bin/x64/Release/AudioOutputIndicatorSetup.msi`. The MSI project
uses the WiX Toolset SDK and restores it through NuGet; a separate WiX
installation is not required. To load and edit the WiX project in Visual
Studio, install the **HeatWave for Visual Studio** extension.

![Screenshot 1](img/aoi_screen1.jpg)

![Screenshot 2](img/aoi_screen2.jpg)


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/michaeldudek)

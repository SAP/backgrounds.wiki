<img src="https://github.com/SAP/backgrounds/blob/main/readme_images/backgrounds_banner_github.png" width="879"><br/>

<br/>

## Configuration profile keys

**Here you can find information about all app settings that can be configured using a configuration profile:**

[HidePredefinedBackgrounds](#HidePredefinedBackgrounds)    
[LogoImages](#LogoImages)    
[PredefinedBackgrounds](#PredefinedBackgrounds)    
<br/>
<a name="HidePredefinedBackgrounds"/>

---------------------------------------------------------------------------
```
key:	HidePredefinedBackgrounds
value:	a boolean
```

If set to `true`, the predefined backgrounds included in the application (or specified using the `PredefinedBackgrounds` key), will not be displayed. If set to `false`, the predefined backgrounds cannot be hided by the user.

<a name="LogoImages"/>

---------------------------------------------------------------------------
```
key:	LogoImages
value:	an array of dictionaries
```

This key allows to specify logos that then can be embedded into the background image. The following keys are supported in a dictionary:

[LogoData](#LogoData)    
[LogoName](#LogoName)    
[LogoPath](#LogoPath)    
[LogoSize](#LogoSize)    
[LogoSizeLocked](#LogoSizeLocked)    
[LogoXPosition](#LogoXPosition)    
[LogoXPositionLocked](#LogoXPositionLocked)    
[LogoYPosition](#LogoYPosition)    
[LogoYPositionLocked](#LogoYPositionLocked)    

<a name="LogoData"/>

---------------------------------------------------------------------------
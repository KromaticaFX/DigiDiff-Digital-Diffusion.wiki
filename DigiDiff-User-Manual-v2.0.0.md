# DigiDiff V2.0 Reference Manual

*March 2025*

## Thank you for purchasing DigiDiff

As a cinematographer first, I am uniquely positioned to not only wield incredible tools made by others but also to create new ones for fellow creatives. DigiDiff is one such tool. Hundreds of hours have been poured into its development, and I hope it becomes a valuable asset in your storytelling toolkit.

I believe powerful creative tools should be accessible to all filmmakers. This is why DigiDiff will always be available as a one-time purchase, and never locked behind a subscription model. As your colleague in this industry, I'm committed to developing tools that empower our community while keeping them financially accessible to all creators.

*Jake Baine*  
*Founder of Kromatica*

## Contents

1. Overview ....................................................................... 04
2. Getting Started ............................................................. 05
3. Using DigiDiff ............................................................... 06
4. Performance & Optimization ....................................... 12
5. Future Roadmap, Feedback & Feature Requests ....... 14

## 1.0 Overview

DigiDiff is a tool designed to emulate the characteristics of diffusion filters. While it's impossible to replicate the complicated physics of the optics in real filters— you can get pretty damn close.

DigiDiff is color space-aware and performs all processing in scene-referred linear space to achieve more photometrically accurate results.* It is compatible with industry-standard color management pipelines such as RCM and ACES.

Currently, DigiDiff Is compatible with almost every camera log gamma on the market. Additional gammas will be added with future updates.

*Colorspace-aware when correctly set up

## 2.0 Getting Started

### 2.1 System Requirements

- Apple Silicon Macs (macOS 13.0+)
- Windows 10/11 with NVIDIA GPU (4GB+ VRAM)
- Internet connection for activation & deactivation

### 2.2 Installation & Activation

When unactivated, DigiDiff will be in 'Demo Mode'. Demo mode will work as normal but will overlay a watermark over your footage until activated. This will allow you to audition the effect.

To activate the plugin, copy the license code included with your purchase into the license code field in the plugin's GUI and click "Activate." An internet connection is required for activation or deactivation of your license. Once activated, the plugin can be used offline without needing an internet connection.

Each license includes two seats, allowing DigiDiff to be activated on two systems simultaneously. The number of available seats is displayed within the plugin's GUI.

If your project contains multiple instances of DigiDiff, you only need to activate it once. Simply activate any single instance of DigiDiff, save your project, and exit DaVinci Resolve. When you relaunch Resolve, the activation will automatically apply to all DigiDiff instances in your project, eliminating the need to activate each one individually.

### 2.3 Updates

DigiDiff will receive updates that enhance functionality, resolve issues, and introduce new features. The application automatically checks for available updates in the background. When an update is detected, DigiDiff will display a notification prompting you to install the latest version.

<img width="484" alt="Screenshot 2025-04-09 at 12 27 21 PM" src="https://github.com/user-attachments/assets/f5bea2d6-7e44-43ef-a45a-0910fb864e83" />


When an update is available, install it directly through the Help menu by clicking the Download Update button. You can also manually check for updates using the Check for Update button.

<img width="481" alt="Screenshot 2025-04-09 at 12 27 25 PM" src="https://github.com/user-attachments/assets/5216dd37-02fd-4f7e-982f-d1d176cfc626" />


## 3.0 Using DigiDiff

### 3.1 Grading with DigiDiff

To achieve optimal results, place DigiDiff at the beginning of your node graph, with only noise reduction tools positioned before it. You can optionally place linear-based corrections prior to DigiDiff, but be aware that applying corrections prior to the DigiDiff node can alter how the diffusion is calculated and may lead to undesirable outcomes. All correction and grading adjustments should happen downstream from DigiDiff.

<img width="853" alt="Screenshot 2025-04-09 at 12 27 34 PM" src="https://github.com/user-attachments/assets/968ec27e-be73-4530-8280-638114a64d72" />

If you're working within a color-managed workflow, insert DigiDiff directly after converting your footage to your working space.

Selecting the correct camera gamma that matches your footage is crucial when using DigiDiff. Using an incorrect gamma can result in inaccurate effects. If your camera's gamma is not available in DigiDiff, you can use a Color Space Transform node before DigiDiff to convert your source footage gamma to one of the supported gammas.

DigiDiff converts your source gamma into a scene-referred linear space for accurate manipulation and processing. After processing, it outputs the final image back in the original gamma it received.

### 3.2 Using DigiDiff with ACEScct

DigiDiff currently supports ACES workflows using ACEScct & ACEScc color space.

To use DigiDiff with ACES in Resolve:

1. Set your 'color science' mode to ACEScct
2. Configure your ACES Input/Output transforms as needed
3. Ensure gamma within DigiDiff is set to 'ACEScct' when applying DigiDiff to footage

<img width="851" alt="Screenshot 2025-04-09 at 12 27 39 PM" src="https://github.com/user-attachments/assets/59f08044-0eae-49e2-91a0-dfacf5f0d8b6" />


### 3.3 Using DigiDiff with RCM

1. Set 'color science' mode to 'DaVinci YRGB Color Managed'
2. Set 'color processing mode' to HDR
3. Configure output color space as needed
4. Ensure gamma is set to 'DaVinci Intermediate' within the DigiDiff

<img width="824" alt="Screenshot 2025-04-09 at 12 27 44 PM" src="https://github.com/user-attachments/assets/23452245-1224-4f41-a142-e7d207bc3633" />

### 3.4 Using DigiDiff within a manually color managed workflow

DigiDiff is compatible with custom color management workflows. For optimal results:

1. Position DigiDiff immediately after converting from camera space to working space
2. Place DigiDiff first in your node graph (though experimentation is encouraged)
3. Match DigiDiff's gamma setting to your working space

<img width="809" alt="Screenshot 2025-04-09 at 12 27 48 PM" src="https://github.com/user-attachments/assets/55a534e3-6dd7-45ee-b89f-0748b09c40a3" />


### 3.5 DigiDiff GUI

#### Basic Controls:

Currently supported working spaces include:
- LogC3
- DaVinci Intermediate
- ACEScct
- Slog-3
- Rec.709
- LogC4
- Canon Log 2
- Canon Log 3
- Panasonic V-Log
- FUJI F-Log
- Fuji F-Log2
- RED Log3G10
- Z-CAM Z-Log
- Apple Log
- Nikon N-Log
- DJI D-Log
- Leica L-Log
- GoPro ProTune
- BMD Film Gen 5

**Input Gamma:**  
Select the gamma of your footage for proper handling.

> Converting from display-referred to scene-referred color space is, technically speaking, impossible. Therefore, the sRGB gamma option provides only an approximate method for calculating the diffusion effect on display-referred footage. Using this option may result in less accurate or inconsistent effects compared to working directly with scene-referred data.

**Preset:**  
Select either system presets or custom, user-created presets.

> **A statement about filter presets:**
> 
> DigiDiff is not a replacement for analogue filters, but rather an extension of them. In the same way digital film emulation does not replace physical film, but instead extends its capabilities.
> 
> DigiDiff aims to replicate the look of physical filters with the added flexibility of the digital medium. It is currently computationally impossible to recreate the physics of light with 1:1 accuracy. Because of this, we do not claim that our filter presets are 100% identical to their physical counterparts. They are close, but discrepancies will exist. These presets are meant to give users a very close match to the falloff profile that these physical filters provide.

**Overall Strength:**  
Adjust the strength of the overall diffusion profile.

**Overall Size:**  
Adjust the overall size of the diffusion.

### DiffDesigner:

This section is for users to design their own custom diffusion presets.

<img width="518" alt="Screenshot 2025-04-09 at 12 28 21 PM" src="https://github.com/user-attachments/assets/41de84cd-2fc7-4438-a25c-86c2031953d9" />


**Core, Body & Falloff:**  
Each of these sections correspond to their respective areas of diffusion bloom.

<img width="515" alt="Screenshot 2025-04-09 at 12 28 26 PM" src="https://github.com/user-attachments/assets/8804c26b-90ae-498b-ac7a-7454f0473e4c" />


**Strength & size within cores:**  
Both the strength and size sliders within each core will adjust the core accordingly. It is important to know that each core builds upon the last, so you must have a holistic view of the entire bloom profile when designing a preset.

**Custom Preset:**  
Name your custom preset here. You can also update a preset after making changes or remove a preset here as well.

### Experimental:

**Threshold:**  
This parameter allows you to limit the diffusion effect to pixels above a specified luminance threshold. The value represents the percentage of the image to which the effect is applied. A setting of 100 means the diffusion affects 100% of the image, applying uniformly to all pixels. A value of 50 indicates that the effect is only applied to pixels with luminance values above 50%.

For the most realistic effect, it is recommended to leave this parameter at 100, as physical diffusion filters in the real world affect the entire image without differentiating between pixels. However, we've included the ability to adjust this threshold to encourage creative experimentation. By clamping the effect to certain luminance levels, you can achieve unique and unconventional visual effects, which can be useful for specialized look development or artistic purposes.

**Consistent Exposure:**  
By default, the exposure is maintained at a consistent level regardless of the diffusion strength. Disabling this option allows the overall exposure of the image to increase as you enhance the diffusion strength, reflecting the physics of how light behaves when emitted through a screen.

For accurate and realistic results, it is recommended to leave exposure consistency enabled. However, the option to deactivate it has been included to encourage experimentation during look development. Allowing the image exposure to increase with the diffusion strength can produce experimental, dreamy, and ethereal looks, which may be valuable for creating unique visual looks.

### Edge:

**Threshold:**  
The diffusion effect can behave unpredictably when light sources extend beyond the frame boundaries. This option allows you to choose different extrapolation methods for calculating the effect beyond the edges of the frame.

- **None:** No extrapolation (vignetting will appear as you adjust diffusion size)
- **Mirrored:** Mirrors pixels beyond the edges of the frame.
- **Repeated:** Repeats pixels beyond the edges of the frame.

### License:

**Used Seats:**  
This field displays the number of license seats currently available for activation.

**License Key:**  
Use this field to enter your purchased license key for plugin activation.

## 4.0 Performance & Optimization

DigiDiff's playback performance depends on your system specifications. Most users can achieve real-time 24fps playback with 1080p timelines under standard configurations. Our development team continuously optimizes performance through regular updates.

Real-time playback of 4K timelines demands more powerful hardware due to the increased processing requirements.

### Resolution Scaling:

As of 2.0, DigiDiff is resolution independent, meaning the diffusion will look the same at 1080p as it will at 4K UHD. If you are unable to get realtime playback at 4K on your system, we recommend dropping your timeline resolution to 1080p while working and then returning to your delivery resolution before exporting.

### Performance Improvement Methods:

If working at 4K resolutions and maintaining realtime playback are important to your workflow, we recommend some of the following methods.

**Resolve Render Cache (Recommended):**  
Enable 'Render Cache' with the 'smart' setting for optimal performance. This allows Resolve to cache your timeline to disk in the background while you work, requiring only a few seconds per clip to achieve real-time playback.

<img width="560" alt="Screenshot 2025-04-09 at 12 28 38 PM" src="https://github.com/user-attachments/assets/84204b76-5c72-4f27-8f3b-a1b0aa4f74ee" />

**Timeline Playback Resolution:**  
For real-time 4K playback, set your timeline playback resolution to 'half'.

<img width="572" alt="Screenshot 2025-04-09 at 12 28 41 PM" src="https://github.com/user-attachments/assets/1a34bd61-bd46-493e-9afb-c39b7614711e" />

## 5.0 Future Roadmap, Feedback & Requests

We are a small team committed to delivering stable, reliable software. Rather than rushing features, we take a focused approach to ensure each update meets our quality standards. While we have many ideas for DigiDiff's future, we carefully prioritize development to maintain this standard.

For real-time updates on upcoming features and development progress, we recommend joining our Discord community and monitoring our Github page. We have exciting developments in the pipeline and look forward to sharing them with you.

Your input shapes our development. We encourage you to share feedback or feature requests through these channels as well.

---

For support, email:  
support@kromatica.co
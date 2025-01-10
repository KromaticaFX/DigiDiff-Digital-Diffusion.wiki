# DigiDiff Reference Manual
v1.0 | January 2025

## Table of Contents
1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Using DigiDiff](#using-digidiff)
4. [Performance & Optimization](#performance--optimization)
5. [Future Roadmap, Feedback & Feature Requests](#future-roadmap-feedback--feature-requests)

---

Thank you for purchasing DigiDiff.

As a cinematographer first, I am uniquely positioned to not only wield incredible tools made by others but also to create new ones for fellow creatives. DigiDiff is one such tool. Hundreds of hours have been poured into its development, and I hope it becomes a valuable asset in your storytelling toolkit.

I believe powerful creative tools should be accessible to all filmmakers. This is why DigiDiff will always be available as a one-time purchase, and never locked behind a subscription model. As your colleague in this industry, I'm committed to developing tools that empower our community while keeping them financially accessible to all creators.

*Jake Baine*  
Founder of Kromatica

## 1. Overview

DigiDiff is a tool designed to emulate the characteristics of diffusion filters. While it's impossible to replicate the complicated physics of the optics in real filters— you can get pretty damn close.

DigiDiff is color space-aware and performs all processing in scene-referred linear space to achieve more photometrically accurate results.* It is compatible with industry-standard color management pipelines such as RCM and ACES.

Currently, DigiDiff supports a wide variety of camera manufacturers, with additional support to be added over time through regular updates.

*Colorspace-aware when correctly set up

## 2. Getting Started

### 2.1 System Requirements

DigiDiff is compatible only with Apple Silicon-based Macs and Windows systems equipped with NVIDIA GPUs. For optimal performance, it is recommended to have at least 4GB of VRAM.

An internet connection is required to activate and deactivate DigiDiff.

### 2.2 Installation & Activation

When unactivated, DigiDiff will be in 'Demo Mode'. Demo Mode will only display the first frame of your footage but will fully respond to all parameter adjustments. This allows you to audition DigiDiff on your footage before purchasing a license.

To activate the plugin, copy the license code included with your purchase into the license code field in the plugin's GUI and click "Activate." An internet connection is required for activation or deactivation of your license. Once activated, the plugin can be used offline without needing an internet connection.

Each license includes two seats, allowing DigiDiff to be activated on two systems simultaneously. The number of available seats is displayed within the plugin's GUI.

If your project contains multiple instances of DigiDiff, you only need to activate it once. Simply activate any single instance of DigiDiff, save your project, and exit DaVinci Resolve. When you relaunch Resolve, the activation will automatically apply to all DigiDiff instances in your project, eliminating the need to activate each one individually.

### 2.3 Updates

DigiDiff will receive updates that enhance functionality, resolve issues, and introduce new features. The application automatically checks for available updates in the background. When an update is detected, DigiDiff will display a notification prompting you to install the latest version.

When an update is available, you can easily install it through the plugin's interface. Simply navigate to the Help section in the GUI, where you'll find the Download Update button. This button becomes active whenever a new version is detected, allowing you to quickly obtain the latest release.

## 3. Using DigiDiff

### 3.1 Grading with DigiDiff

To achieve optimal results, place DigiDiff at the beginning of your node graph, with only noise reduction tools positioned before it. You can optionally place linear-based corrections prior to DigiDiff, but be aware that applying corrections prior to the DigiDiff node can alter how the diffusion is calculated and may lead to undesirable outcomes. All correction and grading adjustments should happen downstream from DigiDiff.

If you're working within a color-managed workflow, insert DigiDiff directly after converting your footage to your working space.

Selecting the correct camera gamma that matches your footage is crucial when using DigiDiff. Using an incorrect gamma can result in inaccurate effects. If your camera's gamma is not available in DigiDiff, you can use a Color Space Transform node before DigiDiff to convert your source footage gamma to one of the supported gammas.

DigiDiff converts your source gamma into a scene-referred linear space for accurate manipulation and processing. After processing, it outputs the final image back in the original gamma it received.

### 3.2 Using DigiDiff with ACEScct

DigiDiff currently supports ACES workflows using ACEScct color space. Support for ACEScc will be added in a future update.

To use DigiDiff with ACES in Resolve:

1. Set your 'color science' mode to ACEScct
2. Configure your ACES Input/Output transforms as needed
3. Ensure gamma within DigiDiff is set to 'ACEScct' when applying DigiDiff to footage

### 3.3 Using DigiDiff with RCM

1. Set 'color science' mode to 'DaVinci YRGB Color Managed'
2. Set 'color processing mode' to HDR
3. Configure output color space as needed
4. Ensure gamma is set to 'DaVinci Intermediate' within the DigiDiff

### 3.4 Using DigiDiff within a manually color managed workflow

DigiDiff is compatible with custom color management workflows. For optimal results:

1. Position DigiDiff immediately after converting from camera space to working space
2. Place DigiDiff first in your node graph (though experimentation is encouraged)
3. Match DigiDiff's gamma setting to your working space

### 3.5 DigiDiff GUI

#### Basic Controls:

Currently supported working spaces include:
- Log-C
- DaVinci Intermediate
- ACEScct
- Slog-3
- Rec.709

Additional working spaces will be added in future updates.

#### Input Gamma:
Select the gamma of your footage for proper handling.

Converting from display-referred to scene-referred color space is, technically speaking, impossible. Therefore, the sRGB gamma option provides only an approximate method for calculating the diffusion effect on display-referred footage. Using this option may result in less accurate or inconsistent effects compared to working directly with scene-referred data.

#### Diffusion Strength:
Adjust the strength of the diffusion.

#### Threshold:
This parameter allows you to limit the diffusion effect to pixels above a specified luminance threshold. The value represents the percentage of the image to which the effect is applied. A setting of 100 means the diffusion affects 100% of the image, applying uniformly to all pixels. A value of 50 indicates that the effect is only applied to pixels with luminance values above 50%.

For the most realistic effect, it is recommended to leave this parameter at 100, as physical diffusion filters in the real world affect the entire image without differentiating between pixels. However, we've included the ability to adjust this threshold to encourage creative experimentation. By clamping the effect to certain luminance levels, you can achieve unique and unconventional visual effects, which can be useful for specialized look development or artistic purposes.

#### Consistent Exposure:
By default, the exposure is maintained at a consistent level regardless of the diffusion strength. Disabling this option allows the overall exposure of the image to increase as you enhance the diffusion strength, reflecting the physics of how light behaves when emitted through a screen.

For accurate and realistic results, it is recommended to leave exposure consistency enabled. However, the option to deactivate it has been included to encourage experimentation during look development. Allowing the image exposure to increase with the diffusion strength can produce experimental, dreamy, and ethereal looks, which may be valuable for creating unique visual looks.

#### Edge:
The diffusion effect can behave unpredictably when light sources extend beyond the frame boundaries. This option allows you to choose different extrapolation methods for calculating the effect beyond the edges of the frame.

- None: No extrapolation (vignetting will appear as you adjust diffusion size)
- Mirrored: Mirrors pixels beyond the edges of the frame
- Repeated: Repeats pixels beyond the edges of the frame

#### License:
- Used Seats: This field displays the number of license seats currently available for activation
- License Key: Use this field to enter your purchased license key for plugin activation

## 4. Performance & Optimization

DigiDiff's playback performance depends on your system specifications. Most users can achieve real-time 24fps playback with 1080p timelines under standard configurations. Our development team continuously optimizes performance through regular updates.

Real-time playback of 4K timelines demands more powerful hardware due to the increased processing requirements.

### Resolution Scaling:

When switching from 1080p to 4K timelines, DigiDiff's diffusion size will need to be adjusted. A diffusion size of 15.0 in 1080p corresponds to 30.0 in 4K due to a doubling in resolution. Remember to double your diffusion settings when changing from 1080p to 4K.

We are working to streamline resolution switching in future updates to eliminate the need for manual diffusion size adjustments. If you find the diffusion size to not adhere to the doubling rule, remove and re-apply DigiDiff to your selected node to refresh.

### Performance Improvement Methods:

If working at 4K resolutions and maintaining realtime playback are important to your workflow, we recommend some of the following methods.

#### Resolve Render Cache (Recommended):
Enable 'Render Cache' with the 'smart' setting for optimal performance. This allows Resolve to cache your timeline to disk in the background while you work, requiring only a few seconds per clip to achieve real-time playback.

#### Timeline Playback Resolution:
For real-time 4K playback, set your timeline playback resolution to 'half'. Note that this will make DigiDiff's diffusion size appear larger due to the reduced resolution. The diffusion size will return to normal when you switch back to full resolution.

## 5. Future Roadmap, Feedback & Feature Requests

We are a small team committed to delivering stable, reliable software. Rather than rushing features, we take a focused approach to ensure each update meets our quality standards. While we have many ideas for DigiDiff's future, we carefully prioritize development to maintain this standard.

For real-time updates on upcoming features and development progress, we recommend joining our Discord community and monitoring our Github page. We have exciting developments in the pipeline and look forward to sharing them with you.

Your input shapes our development. We encourage you to share feedback or feature requests through these channels as well.

---

For support, email: support@kromatica.co

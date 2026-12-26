# Photon Exposure Engine

Photon is a **light meter and exposure calculator for Android 6.0 and later**. Measure a scene with your phone’s camera or enter a reading in lux. Set the aperture to find a shutter speed, or fix the shutter speed to find an aperture. The [desktop calculator](#desktop-calculator) takes lux readings and uses the same film profiles.

| Aperture priority | Shutter priority | Camera light meter |
|:---:|:---:|:---:|
| <a href="screenshots/calcolatore-digitale.png"><img src="screenshots/calcolatore-digitale.png" width="264" alt="Android in dark mode with the aperture dial set to f/5.6 at ISO 100 and 1,250 lux"></a> | <a href="screenshots/android-shutter.png"><img src="screenshots/android-shutter.png" width="264" alt="Android in light mode with the shutter dial set to 1/125 s"></a> | <a href="screenshots/camera-light-meter.png"><img src="screenshots/camera-light-meter.png" width="264" alt="Area metering on a desk by a window, showing 7.85 EV at ISO 100 and a brightness histogram"></a> |

## Meter a scene on Android

Tap **Measure with camera**. Choose **Frame** for the whole scene, **Center** for the middle quarter, or **Spot** for a small detail. In **Area** mode, drag a box around your subject. The amber rectangle above isolates the desk from the darker window.

**Meter a photo** holds a reading from a still image. Tap **Use in calculator** to bring the measured exposure value and camera settings into the calculator.

## Set the exposure

Choose the ISO, then tap a mark or drag along the numbered ring. The amber index follows the selected value. You can also use the dropdown or the **−** and **+** buttons.

| To control | Choose | What changes |
|---|---|---|
| Depth of field | **Aperture** | The iris closes as the f-number increases. Photon calculates the shutter speed. |
| Motion blur | **Shutter** | Set the exposure time and Photon calculates the aperture. On the ring, **125** means 1/125 s and **1″** means one second. |

On Android, tap **Calculate shutter speed** or **Calculate aperture** for the first result. Turning the dial then updates the result and the exposure map. The map highlights the selected combination and lists other settings that give the same exposure.

## Long exposures on film

Choose **Analog** and select your film stock. In this example, the photographer rates **Ilford HP5+ 400** at ISO 100. At 6 lux and f/11, the metered time is **50.4 seconds**. Photon corrects for reciprocity failure and gives a film exposure of **2 minutes 50 seconds**.

| Film and aperture | Meter time and film time | Saved exposure |
|:---:|:---:|:---:|
| <a href="screenshots/android-film.png"><img src="screenshots/android-film.png" width="264" alt="Ilford HP5+ 400 selected for a candlelit scene at f/11"></a> | <a href="screenshots/esposizione-pellicola.png"><img src="screenshots/esposizione-pellicola.png" width="264" alt="A meter reading of 50.4 seconds corrected to 2 minutes 50 seconds, with a table of equivalent settings"></a> | <a href="screenshots/registro-scatti.png"><img src="screenshots/registro-scatti.png" width="264" alt="Saved exposure with the film stock, both exposure times and a location note"></a> |

Save the reading with a note to find it again in the exposure log.

<details>
<summary>How Photon converts lux to EV and adjusts for ISO</summary>

<a href="screenshots/android-formulas.png"><img src="screenshots/android-formulas.png" width="342" alt="Photon’s Android formula guide showing the conversion from lux to EV and the ISO correction"></a>

</details>

## Desktop calculator

Enter the lux reading from an external meter. Click a mark or drag around the dial with the mouse. The result and highlighted row update as you move. At 1,250 lux and ISO 100, moving from f/2 to f/8 changes the displayed time from 1/125 s to 1/8 s.

<a href="screenshots/desktop.png"><img src="screenshots/desktop.png" width="900" alt="Desktop calculator showing an aperture of f/5.6, a shutter speed of 1/16 s and the corresponding highlighted row in the exposure map"></a>

<details>
<summary>Shutter priority, film correction, exposure log and formulas on desktop</summary>

| Shutter priority | Film correction in light mode |
|:---:|:---:|
| <a href="screenshots/desktop-shutter.png"><img src="screenshots/desktop-shutter.png" width="410" alt="Desktop shutter dial at 1/125 s with f/2 highlighted in the exposure map"></a> | <a href="screenshots/desktop-film.png"><img src="screenshots/desktop-film.png" width="410" alt="Light desktop theme showing the corrected exposure time for Ilford HP5+ 400"></a> |

| Exposure log | Formula guide |
|:---:|:---:|
| <a href="screenshots/desktop-log.png"><img src="screenshots/desktop-log.png" width="410" alt="Desktop exposure log with a saved film exposure and note"></a> | <a href="screenshots/desktop-formulas.png"><img src="screenshots/desktop-formulas.png" width="410" alt="Desktop reference for lux, ISO and exposure calculations"></a> |

</details>

Each device keeps its own exposure log. Camera metering and lens calibration are available on Android.

*Select any screenshot to view it at full size. The examples use sample readings. The Android screens were rendered with Robolectric and the desktop screens with JavaFX. The viewfinder replays a sample scene from the Android Emulator.*

## Terms of use

Using the app requires purchasing the official commercial version through Google Play. The author reserves the rights to copy, modify, and redistribute the software. For licensing inquiries, contact [Antonio Dicorato](mailto:antoniodicoratoinfodev@gmail.com).

© 2026 Antonio Dicorato. Proprietary software. All rights reserved.

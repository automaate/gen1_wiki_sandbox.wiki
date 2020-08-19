# ![Microchip Technology](images/mhgs.png) Creating a New Design

Create a new project in Legato composer is made simple by using the new project wizard that guides you step-by-step through the project creation process. The wizard prompts you to enter the settings needed and help to create the necessary files for you. You can create your own project design or use the standard template.

When you have completed the steps, Legato composer automatically establishes the screen designer based upon the settings defined by the wizard.

To create a new project, select **File > New** and select **Yes** when prompted to **Create New Design?**. Follow the instructions of the wizard.

The wizard creates a generate cache file (.zip) and a desgin file (.zip) file.

The wizard supports a **display configuration** setting. To set the display resolution enter a qualifed width and height in the **Width** and **Height** fields. Alternatively, the **Presets** selection can be used to automatically set width and height by selecting one of the predefined resolutions. For example, the image below set Presets to HVGA which automatically set the resolution to 480x320.

![Microchip Technology](images/lcug_wizard_display_resolution.png)

The wizard supports a **Color Mode** setting. To set the color mode, select a color format from the available options.
For example, the image below has selected RGB_565 which is 16bits per pixel. A size of a single frame buffer is displayed to provide an estimate of the amount of video memory required to support display rendering.

![Microchip Technology](images/lcug_wizard_display_colormode.png)

The wizard supports a **Memory Profile** setting. To set the memory profile, select a profile from the available options. This setting is board specific. The example below, is using a default memory profile.

![Microchip Technology](images/lcug_wizard_display_memory.png)

The wizard supports a **Project Template** setting. When selected, this setting automatically populates the screen designer window with a standardized UI. The example below, is using the standardized template UI which is similar to the legato_quickstart UI.

![Microchip Technology](images/lcug_wizard_project_template.png)


Click **finish** to finalize your new project.



***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
# ![Microchip Technology](images/mhgs.png) Add a New Font

It’s time to add a new font. You’ll start by working on the  user interface created from Add a New Scheme tutorial.

The styling of text in Legato UIs can be modified with fonts. A font is a combination of a typeface, size, pitch, spacing, and other characteristics that define the look of text.  Fonts are a attribute of strings. There are no default fonts, theys must be created by the user.

When you have completed the steps...

## Add a Font

The Font manager is used to create and manage fonts. Follow these steps to create a font:

1. Select **Asset->Fonts** to launch the Font Manager window. You will notice that a font already exists. This was created by the New Project wizard. You will need to create your own.

![Microchip Technology](images/lcug_quickstart_fontmanager.png)

1.  Add a new font to the list of fonts. Select the **+** icon on the Font pane. Alternatively, you can click
**File->Import**. Both selections will launch the **Import Font** file browser. Select font family contained in **NotoSans-BoldItalic.ttf**.

![Microchip Technology](images/lcug_quickstart_fontimport.png)

2.  Rename the font name and size defaults.  Under **Font Options**, set Name field to **LabelWidgetFont** and set Size field to **20**.

![Microchip Technology](images/lcug_quickstart_fontedit.png)

3. Select **Preview** tab to observe the changes.

![Microchip Technology](images/lcug_quickstart_fontpreview.png)

Close File Manager window


Click **File > Save** to finalize your new font addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new Font tutorial, you learned how to use the Font Manager window to add a new Font to your existing screen design.  You also learned that the font name and size can be customized and previewed. At this point, you’re ready create a String to assign the font. Go to the next tutorial in this series: [How to add a string](./UserGuide-LGC_AddString).

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
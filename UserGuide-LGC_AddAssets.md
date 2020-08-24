# ![Microchip Technology](images/mhgs.png) Add a New Assets

It’s time to add a new assets. You’ll start by working on the user interface created from Add New Design.

 We need to a new Screen, informational text, color layout, and a exit button icon. Before we start with those new items we have to create foundational items caled assets to be used by future additions. These are:

* Font
* String
* Scheme
* Image

# Add a Font

The Font manager is used to create and manage fonts. Follow these steps to create a font:

1. Select **Asset->Fonts** to launch the Font Manager window. You will notice that font **NotoSans_Regular** already exists. This was created by the New Project wizard. Legato is installed with an extensize set of fonts. These are located at: gfx/middleware/legato/composer/assets/font. We will add a new Font for our Text.

![Microchip Technology](images/lcug_quickstart_fontmanager.png)

1.  Add a new font to the list of fonts. Select the **+** icon on the Font pane. Alternatively, you can click
**File->Import**. Both selections will launch the **Import Font** file browser. Select font family contained in **NotoSans-BoldItalic.ttf**.

![Microchip Technology](images/lcug_quickstart_fontimport.png)

2.  Rename the font name and size defaults.  Under **Font Options**, set Name field to **LabelWidgetFont** and set Size field to **20**.

![Microchip Technology](images/lcug_quickstart_fontedit.png)

3. Select **Preview** tab to observe the changes.


## Create a String 

Now that we have a font we can create a String. The String manager is used to create new strings. Multiple strings can be created; they can all share the same font if desired.

1. Select **Asset->Strings** to launch the String Manager window.

![Microchip Technology](images/lcug_quickstart_stringmanager.png)

2.  Add a new string to the list of string. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new scheme named **String**.

![Microchip Technology](images/lcug_quickstart_stringadd.png)

3.  Rename the **String** to **LabelWidgetString**. Select **String**. This will activate the **String** edit field left of the list. Use the Name field to rename String to **LabelWidgetString**. An optional description can be applied. Insert **NewDesign** in the Value field. 


4. Set Language to Default

5. Set  Value field to **Legato Graphics Composer**.

6. Font field to **LabelWidgetFont**. 

![Microchip Technology](images/lcug_quickstart_stringrename.png)

3. Close the String Manager.

## Add a Scheme

The color of the label and text is maintained by a scheme palette which defines colors for specific areas of a widget.  In tutorial, we will create a color scheme for the LabelWidget which will define color for the LabelWidget background and text.

Click **Schemes** to view the Scheme pane. It appears at the bottom right of the screen designer area on the left side of Legato composer. If you don’t see the Scheme pane, click **Window -> Reset Windows** in the menu bar.

1.  Add a new scheme to the list of schemes. Select the **+** icon on the Schemes pane.  This will add a new scheme named **Scheme**.

![Microchip Technology](images/lcug_quickstart_schemeadd.png)

2.  Rename the **Scheme** to **LabelWidgetScheme**. Select **Scheme**. This will activate the scheme editor. Use the Scheme Editor's name field to change the name.

![Microchip Technology](images/lcug_quickstart_schemerename.png)

3.  Use the Scheme Editor to set the base and text color value for LabelWidgetScheme. The base color will be viewed immediately, the text color will be viewed after added a string to the label.

![Microchip Technology](images/lcug_quickstart_schemecolor.png)

This scheme can be used by one or more Widgets. The result of the LabelScheme addition is illustrated below:

![Microchip Technology](images/lcug_quickstart_schemeaddfinal.png)

## Add a Image

The Image manager is used to add images to the project. Follow these steps to import an image:

1. Select **Asset->Images** to launch the Image Manager window. You will notice that a list of images already exists. This was created by the New Project wizard. You will need to import your own image.

![Microchip Technology](images/lcug_quickstart_imagemanager.png)

Import a new image to the list of images. Select the image icon on the toolbar. Alternatively, you can click
**File->Import RGB Image**. Both selections will launch the **Import RGB Image** file browser. Navigate to:
*<root>gfx/docs/images*. Select **close.png**

![Microchip Technology](images/lcug_quickstart_imageimport.png)



Click **File > Save** to finalize your new font addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In this tutorial, you learned how to use the Assets menu to create a font, string and image. You also learned to use the schemes tab to create a color layout (scheme). At this point, you’re ready to a New Screen.
Go to the next tutorial in this series: [How to add Screen](./UserGuide-LGC_AddScreen).


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
# ![Microchip Technology](images/mhgs.png) Add a Text

It’s time to add Text. You’ll start by working on the user interface created from Add a New Design tutorial.

Text elements in a user interface design help to create a clear clean and attractive message to the user. In Legato, text are a combination of a Scheme, Font, and a Widget for viewing. Therefore, widget is an attribute of a screen, a string is an attribute of a Widget, and a font is an attribute of a string. Combined all together, they make up what is generally called text. Not all widgets can display a string. In this tutorial, we will use a Label Widge to display text.

The first step in adding Text is to create a Font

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


## Create a String 

Now that we have a font we can create a String. The String manager is used to create new strings. Multiple strings can be created; they can all share the same font if necessary.

1. Select **Asset->Strings** to launch the String Manager window.

![Microchip Technology](images/lcug_quickstart_stringmanager.png)

2.  Add a new string to the list of string. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new scheme named **String**.

![Microchip Technology](images/lcug_quickstart_stringadd.png)

2.  Rename the **String** to **LabelWidgetString**. Select **String**. This will activate the **String** edit field left of the list. Use the Name field to rename String to **LabelWidgetString**. An optional description can be applied. Insert **QuickStart** in the Value field. 

## Assign Font to String

A Font can be used by more than one String, In this tutoral, set Font field to **LabelWidgetFont**. 

![Microchip Technology](images/lcug_quickstart_stringrename.png)

3. Close the String Manager.

## Add a Scheme

The color of the label and text is maintained by a scheme palette which defines colors for specific areas of a widget.  In tutorial, we will create a color scheme for the LabelWidget which will define color for the LabelWidget background and text.

The Scheme pane appears at the bottom right of the screen designer area on the left side of Legato composer. If you don’t see the Scheme pane, click **Window -> Reset Windows** in the menu bar.

1.  Add a new scheme to the list of schemes. Select the **+** icon on the Schemes pane.  This will add a new scheme named **Scheme**.

![Microchip Technology](images/lcug_quickstart_schemeadd.png)

2.  Rename the **Scheme** to **LabelWidgetScheme**. Select **Scheme**. This will activate the scheme editor. Use the Scheme Editor's name field to change the name.

![Microchip Technology](images/lcug_quickstart_schemerename.png)

3.  Use the Scheme Editor to set the base and text color value for LabelWidgetScheme. The base color will be viewed immediately, the text color will be viewed after added a string to the label.

![Microchip Technology](images/lcug_quickstart_schemecolor.png)

This scheme can be used by one or more Widgets. The result of the LabelScheme addition is illustrated below:

![Microchip Technology](images/lcug_quickstart_schemeaddfinal.png)

## Assign String to Widget 

Similar to how a Font can be used by more than one String, a String can be used by more than one Widget. In this tutoral, assign String field to **LabelWidgetString**. 

3.  Use the Object Editor to set the string value for LabelWidget. Under Label, click the field next 
to **String** this will display the **Select String** panel. Select **LabelWidgetString** The text string can be viewed immediately, the text color takes on the value of the **LabelWidgetScheme**.

![Microchip Technology](images/lcug_quickstart_stringlabel.png)

![Microchip Technology](images/lcug_quickstart_labelstringset.png)

The result of the LabelWidgetString addition is illustrated below:

![Microchip Technology](images/lcug_quickstart_stringfinal.png)


![Microchip Technology](images/lcug_quickstart_fontpreview.png)

Close File Manager window

Click **File > Save** to finalize your new font addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In this tutorial, you learned how to create text by first creating a font, string and then using a widget to for the viewing. Use also learned that the scheme, font, and string can be reused by multiple receivers. At this point, you’re ready create a new Screen. Go to the next tutorial in this series: [How to add a screen](./UserGuide-LGC_AddScreen).

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
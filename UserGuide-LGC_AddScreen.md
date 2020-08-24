# ![Microchip Technology](images/mhgs.png) Add a New Screen

It’s time to add a new screen. You’ll start by working on the user interface created from Add New Assets.

A UI is like a picture book. Where a complex book has many pages to communicate its message a more complex UI has many Screens to provide appropriate communication to the user. Pages in composer are called Screens. In this guide we will create a screen to display, Text, Image, and a button. The button will be used allow the user to transition from screen1 back to the Home Screen (screen0).

## Add a Screen

The Screens pane is used to create a new screen.

1. Select **Screens** tab to view the screens view

![Microchip Technology](images/lcug_quickstart_screenview.png)

2.  Add a new screen to the list of screens. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new screen named **Screen1** to the project.

![Microchip Technology](images/lcug_quickstart_screenadd.png)

 The new screen is viewed in the screen designer window.

![Microchip Technology](images/lcug_quickstart_screen1.png)



# Add Panel

screen1 is transparent. Add a Panel Widget to the screen to give it a background color.

1. In the Toolbox under Containers, drag the **Panel** widget onto Screen1.

![Microchip Technology](images/lcug_quickstart_screenpaneldrag.png)

 Use the Object Editor to set its exact size and location. Set position to (0,0) and size to (480,320). 

![Microchip Technology](images/lcug_quickstart_screenpaneladd.png)

## Add a Button

2.  We added a Label widget in a previous tutorial. Use that knowledge to add a Panel widget to the screen. By default, a new screen is transparent. In the Toolbox, under Containers, drag **Panel** widget onto Screen1. Use the Object Editor to set its exact size and location to cover Screen1 extents. Set position and size. Set its scheme to **WhiteScheme**.   

![Microchip Technology](images/lcug_quickstart_screenpaneladd.png)

Add a Button widget to the screen. The button widget will provide a control to transition back to screen0.

In the Toolbox under Input, drag the **Button** widget onto Screen1. Use the Object Editor to set its exact size and location. Set position and size.  

Select the image to set for **ButtonWidget0**. Using the Object Editor under the Button section, click **Pressed Image**. The Image Select panel will be displayed, select **Close**. In addition, click **Released Image**. Use the image select panel to select **Close**.

![Microchip Technology](images/lcug_quickstart_imageset.png)

Notice that the button is showing a grey background and is beveled. We need to ensure that the interface is clean and clear. Set the button scheme to **WhiteScheme**. Set Border property to **None**.

![Microchip Technology](images/lcug_quickstart_imagefinal.png)

![Microchip Technology](images/lcug_quickstart_screenbuttonadd.png)

Click **File > Save** to finalize your new Screen addition.

![Microchip Technology](images/lcug_quickstart_save.png)


Text elements in a user interface design help to create a clear clean and attractive message to the user. In Legato, text are a combination of a Scheme, Font, and a Widget for viewing. Therefore, widget is an attribute of a screen, a string is an attribute of a Widget, and a font is an attribute of a string. Combined all together, they make up what is generally called text. Not all widgets can display a string. In this tutorial, we will use a Label Widge to display text.

The first step in adding Text is to create a Font

## Add a Label Widget for Text 

The Toolbox pane appears at the top right of the screen designer area on the right side of Legato composer. If you don’t see the Toolbox pane, click **Window -> Reset Windows** in the menu bar.

1.  Drag a Label widget from the Toolbox to your screen.

![Microchip Technology](images/lcug_quickstart_toolbox.png)

2.  Drag the Label widget so that it is positioned in the bottom half of the screen and centered.

![Microchip Technology](images/lcug_quickstart_labeldrop.png)

3.  Use the Object Editor to set its exact size and location.

![Microchip Technology](images/lcug_quickstart_labelposition.png)

Note: the color of the Label is a default setting. In the next tutorial,  will create a new scheme LabelScheme and set our new Label's scheme property to LabelScheme.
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

In this tutorial, you learned how to use the Screens Pane to add a new interface to your existing design. You learn to add a image and a button. You also learn associate the image onto the button and change the the background color to match the image background. At this point, you’re ready to add behavior.
Go to the next tutorial in this series: [How to add behavior](./UserGuide-LGC_AddBehavior).


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
# ![Microchip Technology](images/mhgs.png) Add a New String

It’s time to add a new string. You’ll start by working on the user interface created from Add a New Scheme tutorial.

The readability of Legato UIs can be modified with Strings. A String is a container which holds a character encoding and fonts and glyphs. Strings are use to make UIs more understandable and usable. They are use for Labels, Buttons and other readability objects.

When you have completed the steps...

## Add a String

The String manager is used to create new strings. 

1. Select **Asset->Strings** to launch the String Manager window.

![Microchip Technology](images/lcug_quickstart_stringmanager.png)

2.  Add a new string to the list of string. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new scheme named **String**.

![Microchip Technology](images/lcug_quickstart_stringadd.png)

2.  Rename the **String** to **LabelWidgetString**. Select **String**. This will activate the **String** edit field left of the list. Use the Name field to rename String to **LabelWidgetString**. An optional description can be applied. Insert **QuickStart** in the Value field. Lastly, set Font to **NotoSans_Regular**. 

![Microchip Technology](images/lcug_quickstart_stringrename.png)

3. Close the String Manager.

3.  Use the Object Editor to set the string value for LabelWidget. The text string will be viewed immediately, the text color takes on the value of the LabelWidgetScheme.

![Microchip Technology](images/lcug_quickstart_stringlabel.png)

The result of the LabelWidgetString addition is illustrated below:

![Microchip Technology](images/lcug_quickstart_stringfinal.png)


Click **File > Save** to finalize your new label addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new Widget tutorial, you learned how to use the Toolbox pane to select and add a new Label widget to your existing screen design. You also learn that the Label's position and size properties can be set using the Object Editor. You also learned that the color of the Label is defaulted to grey. At this point, you’re ready to add a Scheme to affect the color of the Label and text. Go to the next tutorial in this series: [How to add a scheme](./UserGuide-LGC_AddScheme).

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
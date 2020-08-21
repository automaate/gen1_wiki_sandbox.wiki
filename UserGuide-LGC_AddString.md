# ![Microchip Technology](images/mhgs.png) Add a New String

It’s time to add a new string. You’ll start by working on the user interface created from Add a New Font tutorial.

The readability of Legato UIs can be modified with Strings. A String is a container which holds a character encoding and fonts and glyphs. Strings are use to make UIs more understandable and usable. They are use for Labels, Buttons and other readability objects.

When you have completed the steps...

## Add a String

The String manager is used to create new strings. 

1. Select **Asset->Strings** to launch the String Manager window.

![Microchip Technology](images/lcug_quickstart_stringmanager.png)

2.  Add a new string to the list of string. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new scheme named **String**.

![Microchip Technology](images/lcug_quickstart_stringadd.png)

2.  Rename the **String** to **LabelWidgetString**. Select **String**. This will activate the **String** edit field left of the list. Use the Name field to rename String to **LabelWidgetString**. An optional description can be applied. Insert **QuickStart** in the Value field. Lastly, set Font to **LabelWidgetFont**. 

![Microchip Technology](images/lcug_quickstart_stringrename.png)

3. Close the String Manager.

3.  Use the Object Editor to set the string value for LabelWidget. Under Label, click the field next 
to **String** this will display the **Select String** panel. Select **LabelWidgetString** The text string will be viewed immediately, the text color takes on the value of the **LabelWidgetScheme**.

![Microchip Technology](images/lcug_quickstart_stringlabel.png)

![Microchip Technology](images/lcug_quickstart_labelstringset.png)

The result of the LabelWidgetString addition is illustrated below:

![Microchip Technology](images/lcug_quickstart_stringfinal.png)


Click **File > Save** to finalize your new label addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new String tutorial, you learned how to use the String Manager window to add a new string to your existing screen design. You also learn that the string name, value and font values can be set in the manager. You also learn that the Object Editor can be used to set the String to be used by the LabelWidget. At this point, you’re ready to add a new screen to transition to when the eisting QuickStart button recieves an input event. Go to the next tutorial in this series: [How to add a screen](./UserGuide-LGC_AddScreen).


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
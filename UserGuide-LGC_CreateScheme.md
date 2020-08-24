# ![Microchip Technology](images/mhgs.png) Add a New Scheme

The appearance of Legato UIs can be modified with Schemes. A Scheme defines the specific colors elements to set for specific areas of a widget. Schemes are used for display widgets, input widgets and containers. A default scheme (WhiteScheme) is made available for all projects, however, users are encourage to create one or more custom schemes to meet there UI appearance objectives.

Once a scheme is created, it can be used by multiple widgets.

## Add a Scheme

The Scheme pane appears at the bottom right of the screen designer area on the left side of Legato composer. If you don’t see the Scheme pane, click **Window -> Reset Windows** in the menu bar.

1.  Add a new scheme to the list of schemes. Select the **+** icon on the Schemes pane.  This will add a new scheme named **Scheme**. It is eash

![Microchip Technology](images/lcug_quickstart_schemeadd.png)

Use the Scheme Editor to set Scheme properties. Click **Color Table** fields next to color table, to set new colors. The following properties are commonlly set:

* Name
* Color Mode
* Base
* Text

The association of a scheme color field to a widget is explained under the widget Scheme property. Click on the **?** button to launch the Scheme Helper.

The example below show the Button Scheme Helper. A helper is available for each widget.

![Microchip Technology](lcug_newproject_buttonscheme.png)

Click **File->Save** to save your new scheme.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new Scheme tutorial, you learned how to use the Scheme pane to add a new Scheme to your existing screen design.  You also learned that the scheme can be assign to the LabelWidget create in the previous tutorial. At this point, you’re ready to add a String to view on top of the LabelWidget. Go to the next tutorial in this series: [How to add a string](./UserGuide-LGC_AddFont).

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
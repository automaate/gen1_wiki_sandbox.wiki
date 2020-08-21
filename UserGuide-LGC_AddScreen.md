# ![Microchip Technology](images/mhgs.png) Add a New Screen

It’s time to add a new screen. You’ll start by working on the user interface created from Add a New String tutorial.

A UI is lile a picture book. Where a complex book has many pages to communicate its message a more complex UI has many screens to provide an appropriate interface to the user. Pages in composer are called screens. In this tutorial we will create a screen to display an image. We will also add a button to transition back to the Home Screen.

When you have completed the steps...

## Add a Screen

The Screens pane is used to create a new screen.

1. Select **Screens** tab to view the screens view

![Microchip Technology](images/lcug_quickstart_screenview.png)

2.  Add a new screen to the list of screens. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new screen named **Screen1** to the project. The new screen is viewed in the screen designer window.

![Microchip Technology](images/lcug_quickstart_screenadd.png)

2.  We added a Label widget in a previous tutorial. Use that knowledge to add a Panel widget to the screen. By default, a new screen is transparent. In the Toolbox, under Containers, drag **Panel** widget onto Screen1. Use the Object Editor to set its exact size and location to cover Screen1 extents. Set position and size. Set its scheme to **WhiteScheme**.   

![Microchip Technology](images/lcug_quickstart_screenpaneladd.png)

Add a Button widget to the screen. The button widget will provide a control to transition back to screen0.

In the Toolbox under Input, drag the **Button** widget onto Screen1. Use the Object Editor to set its exact size and location. Set position and size.  

![Microchip Technology](images/lcug_quickstart_screenbuttonadd.png)

Click **File > Save** to finalize your new Screen addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new Screen tutorial, you learned how to use the Screens Pane to add a new scren to your existing design. You learn that to add a Panel to set the screen background color. You also learn to add a button to support a transition back to screen0. At this point, you’re ready to add a new image onto the button added to screen1.
Go to the next tutorial in this series: [How to add a Image](./UserGuide-LGC_AddImage).


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)
# ![Microchip Technology](images/mhgs.png) Add a New Interface

It’s time to add a new interface. You’ll start by working on the user interface created from Add a Text guide.

A UI is like a picture book. Where a complex book has many pages to communicate its message a more complex UI has many interfacesa to provide an appropriate communication to the user. Interfaces in composer are called screens. In this guide we will create a screen to display an image and a button. The button will be used allow the user to transition from scren1 back to the Home Screen (screen0).

## Add a Screen

The Screens pane is used to create a new screen.

1. Select **Screens** tab to view the screens view

![Microchip Technology](images/lcug_quickstart_screenview.png)

2.  Add a new screen to the list of screens. Select the **+** icon on the String manager. Alternatively, you can select **File->New** from the menu. This will add a new screen named **Screen1** to the project. The new screen is viewed in the screen designer window.

![Microchip Technology](images/lcug_quickstart_screenadd.png)

## Add a Image

The Image manager is used to add images to the project. Follow these steps to import an image:

1. Select **Asset->Images** to launch the Image Manager window. You will notice that a list of images already exists. This was created by the New Project wizard. You will need to import your own image.

![Microchip Technology](images/lcug_quickstart_imagemanager.png)

Import a new image to the list of images. Select the image icon on the toolbar. Alternatively, you can click
**File->Import RGB Image**. Both selections will launch the **Import RGB Image** file browser. Navigate to:
*<root>gfx/docs/images*. Select **close.png**

![Microchip Technology](images/lcug_quickstart_imageimport.png)

Select the image to set for **ButtonWidget0**. Using the Object Editor under the Button section, click **Pressed Image**. The Image Select panel will be displayed, select **Close**. In addition, click **Released Image**. Use the image select panel to select **Close**.

![Microchip Technology](images/lcug_quickstart_imageset.png)

Notice that the button is showing a grey background and is beveled. We need to ensure that the interface is clean and clear. Set the button scheme to **WhiteScheme**. Set Border property to **None**.

![Microchip Technology](images/lcug_quickstart_imagefinal.png)

## Add a Button

2.  We added a Label widget in a previous tutorial. Use that knowledge to add a Panel widget to the screen. By default, a new screen is transparent. In the Toolbox, under Containers, drag **Panel** widget onto Screen1. Use the Object Editor to set its exact size and location to cover Screen1 extents. Set position and size. Set its scheme to **WhiteScheme**.   

![Microchip Technology](images/lcug_quickstart_screenpaneladd.png)

Add a Button widget to the screen. The button widget will provide a control to transition back to screen0.

In the Toolbox under Input, drag the **Button** widget onto Screen1. Use the Object Editor to set its exact size and location. Set position and size.  

![Microchip Technology](images/lcug_quickstart_screenbuttonadd.png)

Click **File > Save** to finalize your new Screen addition.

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
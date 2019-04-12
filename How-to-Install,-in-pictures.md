Install vvvv Gamma or Alpha, which use the latest version of the VL language.

Click the square in the top left corner to bring out the menu and go to 'Manage Nugets', and then 'Commandline'.

![QuadMenu](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/1_Comand_Line.png)

A command prompt will open. copy and paste this into the command pronpt:
> nuget install VLML -version 0.1.6-alpha
(the image is froma slightly earlier version of the software)

![CMD start](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/2_Command.png)

It will begin to download the VLML nuget, plus CNTK. CNTK is very large (1.3GB) but it doesn;t require you to install Cuda drivers and so on, that you traditionally need for accelerated computing. So it is very convenient. However this may take a few minutes for the package to install the first time.

![Nuget Starts installing](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/2_Command_b.png)

When Nuget the package has installed you should see the message end like this:

![Nuget Finishes installing](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/2_Command_c.png)

On the vvvv VL canvas double right-click to bring up the node-browser and wheel-scroll down to the bottom of the list. You should see VLML with a package symbol. Click this and wait a few seconds for the system to load it.

![reference the Package](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/3_Import_Package.png)

![Loading...](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/4_Adding_dependency.png)

Finally It should appear as a category in the node browser and you will be able to look at the subcategories of the framework.

![The namespace](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/5_Node%20Browser.png)

![SubNamespace List](https://github.com/YanYas/VLMLDocuments/blob/master/documentation_assets/Installing/6_Final_Node_Browser.png)

Enjoy exploring!
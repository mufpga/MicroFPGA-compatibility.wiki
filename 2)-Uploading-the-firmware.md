In order to upload the firmware to the Mojo, you will first need to install [[ISE|https://embeddedmicro.com/pages/installing-ise]] and the [[Mojo IDE|https://embeddedmicro.com/pages/mojo-ide]]. 

:warning: Under later windows version (8 and 10), the ISE might encounter some issues with the PlanAhead and the Xilinx Licence Manager. See [[ISE|https://embeddedmicro.com/pages/installing-ise]] for various fixes and notes in the [[FAQ]].

Once you have verified that you can launch the Mojo IDE and the Xilinx license manager, open the _MicroMojo/Firmware/MicroMojo2.mojo_ file. The Lucid project should look like this:

![project](https://user-images.githubusercontent.com/6367888/42175510-eaae0cf4-7e25-11e8-870f-230f474e73db.PNG)


Click on the build icon: ![build](https://user-images.githubusercontent.com/6367888/42175508-e945206e-7e25-11e8-99ca-782b70b1897d.PNG). Once the compilation done, upload it to Mojo: ![upload](https://user-images.githubusercontent.com/6367888/42175511-ec368c40-7e25-11e8-8e24-e11d06dff6db.PNG).
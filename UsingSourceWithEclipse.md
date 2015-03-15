# Prerequisites #
  1. Get the latest [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/) release supported by the [Google Plugin for Eclipse](http://code.google.com/eclipse).
  1. Install the [Google Plugin for Eclipse](http://code.google.com/eclipse)
  1. Use the Google Plugin for Eclipse to download the GWT SDK for you by following the appropriate [instructions](http://code.google.com/eclipse/docs/getting_started.html).
  1. Install and configure the Open Source Flex SDK compiler
    * Download and install the [Open Source Flex SDK](http://opensource.adobe.com/wiki/display/flexsdk/Downloads)
    * Select `Windows -> Preferences -> Run/Debug -> String Substitution`, then select `New...` to create a new variable named `_MXMLC`
      * Name: `_MXMLC`
      * Value: /complete/path/to/the/`mxmlc`/compiler/executable
      * Description: `Open Source Flex SDK compiler`
  1. Install [EGit](http://www.eclipse.org/egit/download/) for Eclipse


# Checking out gwt-voices using EGit #
  1. Checkout the code
    1. **File > Import > Git > Projects from Git > Clone...**
    1. Set the URI to `https://code.google.com/p/gwt-voices/` which will give you the source code for the gwt-voices library, the source code for the demo (examples), the getting-started launch configuration and the Eclipse project. Click **Next**.
    1. Specify the `master` branch. Click **Next**.
    1. Optionally, consider setting the **Directory** to `/path/to/your/workspace/gwt-voices`, so that your imported project working tree is checked out inside the git clone.
    1. Click **Finish**. Then select the `gwt-voices` clone you just created. Click **Next**.
    1. Select the `Voices` folder. Click **Finish**.
  1. If you have the Checkstyle plugin, right-click on the `Voices` project, select **Properties > Checkstyle**, uncheck **Checkstyle active for this project**, click **OK**.
  1. Navigate to the Eclipse **Problems** view. Right click on one of the SDK Jar errors and select **Quick Fix**. Choose the default fix. Repeat the Quick Fix for the remaining SDK Jar error. The project should now build


# Building a distribution #
  1. Change to the `Voices` directory
  1. Build the code using Apache Ant by typing `ant`
  1. Provide values for the prompted filenames and directory names

# Project Layout #

|  **Directory** | **Description** |
|:---------------|:----------------|
| `src/`         | Library source code. |
| `demo/`     | Drag and drop demo as seen [here](http://allen-sauer.com/com.allen_sauer.gwt.voices.demo.VoicesDemo/VoicesDemo.html). |
| `test/`        | Skeleton launch configuration for quick testing. |

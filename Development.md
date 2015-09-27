## Working with the code

If you are interested in the further development of this add-on, you must first familiarize yourself with the layout of the add-on.

The add-on consists of three parts:
- the source, located in /src/scripts
- the library, located in /src/zips/lib/freeplaneGTD
- the add-on mindmap skeleton in /src/freeplaneGTD.addon.mm

## Tools you'll need

* The editor of your choice for modifying the source (I use IntelliJ Idea, as they were generous to provide me with an open source developer license to continue this add-on)
* Freeplane itself for testing the modifications
* Freeplane development tools add-on installed, for creating the add-on package from inside Freeplane

## How to build your add-on

After you made the modifications of the code, you must open the add-on skeleton in edit mode. You can do this by opening it in Freeplane, and answering no when it asks if it is to be deployed.

From there you use the _Tools -> Developer tools->Package add-on for publication_ action to create your build. This will result in a new file freeplaneGTD-vX.X.X.addon.mm created in the src directory, and Freeplane will try to open/install this file automatically. Choose _Yes_to install your new version. 

Once you installed the new add-on, depending on the changes, you can test your modifications. If you modified the scripts, or the add-on skeleton itself you can see your changes straight away. If you modified the library items, you must restart the Freeplane to see your changes.

See [Release](Release) page to see how you can release your own version.
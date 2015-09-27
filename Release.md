## Release steps

Once you mastered [development](Development) you are ready to release the new version of the add-on.

## Bump up the version

__Before__ you start actual development, make sure the version number is bumped up in the source, and your qualifier is also placed on it. This will result in less headaches, when you do actually try to release the add-on!

### Version numbers

First of all, you must change the version number of the add-on. The version number should more-or-less follow the [semantic versioning](http://semver.org/) recommendations. 
`v<major>.<minor>.<subminor>-branch`
* Major numbers mean complete rewrites, sometimes not backward compatible versions.
* Minor numbers mean new functionality
* Sub-minors mean fixes and minor changes.
* Qualifiers if present show either the state (-beta, -RC1) or the branch of the add-on (-developerName, -featureName)

Please always use qualifier when releasing a non-official version, so the bugs can be tracked back to the origins!

### Where to bump it up?

There are two places in the code where the version number is stored. One in the package skeleton itself, which is responsible for the name of the resulting add-on, and will display in the add-on manager. The other place is the source code, scripts/FreeplaneGTD.groovy uses this as a magic number to be displayed on the about dialog.

Unfortunately I didn't yet find a way to access the add-on version from the add-on itself, using the scripting API, so both numbers must be kept in sync by hand.

## How to distribute the release

The official releases are distributed through the github milestones, as attachments, and are placed in the [Official release page](http://www.itworks.hu/freeplanegtd-release/) as a manual attachment. The development add-on also produces a .version file, that contains the latest version of the add-on so the Freeplane can detect and upgrade it at will.

You can always distribute your own flavors of the add-on at will, as long as you comply with the *GPL V3* license!
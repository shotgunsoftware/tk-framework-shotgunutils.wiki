Welcome to the release notes for this Framework. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.0.6
Updated framework icon.

# v1.0.5
Fixed a bug causing the help screen transitions not to show on Linux.

# v1.0.4
Bug fixes and tweaks.

*Details:*
- Help screen module now hides arrow buttons on the first and last page.
- Fixed issues with help screen object parenting, causing problems on earlier versions of PySide/Shiboken.
- Fixed an issue with object deallocation which was causing crashes on earlier versions of PySide/Shiboken (Nuke 6.3).

# v1.0.3
Changed initialization order so that all data population happens prior to adding objects to the model.

*Details:*
This ensures that by the time signals are emitted by the model, the item data is fully initialized.

# v1.0.2
Fixed a bug causing models to behave erratically when items where nested in a hierarchy.

*Details:*
For more information, see https://github.com/shotgunsoftware/tk-framework-shotgunutils/commit/a4ab39c0bbea8b3f06f7a17c1ba34f9f5ece20cb

# v1.0.1
Minor tweaks to default values formatting.

# v1.0.0
First version of public interface.

# v0.4.0
Breaking interface changes - extracted the overlay parent paramter from the constructor into its own method.

*Details:*
Previously, you had to specify an widget to the Shotgun model constructor. This widget was used
to parent a spinner overlay that was shown on various occasions. This has now been separated out
in its own method (set_overlay_parent) and it is also optional - for small models which don't have
an obvious UI component, it doesn't always make sense to require an overlay.

# v0.3.0
Visual tweaks and bug fixes.

*Details:*
- Changed the interface for the thumb widget to be the same as the list widget
- Added schema generation number for deriving models, allowing them to invalidate caches as they change their internal data representations.
- Improved tooltips.
- Layout and visual tweaks.
- Names are now sorted case insensitive

# v0.2.0
Minor interface changes and bug fixes.

*Details:*
Fixed a number of memory related issues.
Changed some of the async load behaviour.
Added some missing parent parameters to some objects. This is a breaking change.
Added documentation.

# v0.1.2
Fixed a unicode related bug.

# v0.1.1
Tweaks and bug fixes. First stable release.

# v0.1.0
Initial Release.





























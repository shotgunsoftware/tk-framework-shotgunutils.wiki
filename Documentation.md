
The Shotgun Utils Framework contains a collection of helpers and tools to make it easy and 
painless to build consistent looking applications. It contains several modules which can each
be used independently:

- A Shotgun Data Model deriving from `QStandardItemModel` which makes it easy to build responsive,
  data rich applications quickly.
- A delegates framework which makes it easy to build custom views inside QT's view classes. Typically
  used in conjunction with the Shotgun Model.
- A help popup module which makes it easy to deliver interactive documentation queues to users.
- A settings system handles per-user preferences and makes it easy to work with the
  `QSettings` class from within your app code.
- A progress overlay module provides a standardized progress overlay widget which 
  can easily be placed on top of any other QWidget to indicate that work is happening
  and potentially report messages back to the user.

In the following documentation sections, each module is presented in detail with API
reference and code examples.











# Shotgun Model

The shotgun data model helps you build responsive, data rich applications quickly and leverage
QT's build in model/view framework 

<center>
<img src='model_overview.png' class='drop-shadow'>
</center>
 
Inside the `shotgun_model` module you'll find the `ShotgunModel` class which 
is a QT Model class (deriving from `QStandardItemModel`) which makes it easy to hook up a particular Shotgun
query to a view container in QT. This makes it easy to show a list of 
shotgun objects in a UI. The model is cached and responsive and loads
data in the background for a snappy user experience.
 
The Shotgun Model is a custom QT Model specialized for Shotgun Queries. It uses a disk based cache
and runs queries asynchronously to Shotgun in the background for performance. In a nutshell, you 
derive your own model class from it, set up a query, and then hook up your model to a QT View which
will draw the data. The class contains several callbacks and allows for extensive customization, yet
tries to shadow and encapuslate a lot of the details. 

<center>
<img src='model_inheritance.png' class='drop-shadow'>
</center>

For convenience, three different classes are provided, allowing you to choose the right level of encapsulation.

<center>
<img src='model_classes.png' class='drop-shadow'>
</center>

A hello world style example would look something like this, assuming this code is inside a
toolkit app:

```python

# Import the shotgun_model module from the shotgun utils framework
shotgun_model = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_model") 
# Set up alias
ShotgunModel = shotgun_model.ShotgunModel 

# Create a standard QT Tree View
view = QtGui.QTreeView(parent_widget)

# Set up our data backend
model = shotgun_model.SimpleShotgunModel(parent_widget)

# Tell the view to pull data from the model
view.setModel(model)

# load all assets from Shotgun
model.load_data(entity_type="Asset")

```

The above code will create a standard QT treeview of all assets in Shotgun. 






## Class ShotgunModel API Reference

A QT Model representing a Shotgun query.

This class implements a standard `QModel` specialized to hold the contents
of a particular Shotgun query. It is cached and refreshes its data asynchronously.

In order to use this class, you typically subclass it and implement certain key data
methods for setting up queries, customizing etc. Then you connect your class to 
a `QView` of some sort which will display the result. If you need to do manipulations
such as sorting or filtering on the data, connect a `QProxyModel` between your class
and the view.

The model can either be a flat list or a tree. This is controlled by a grouping 
parameter which works just like the Shotgun grouping. For example, if you pull
in assets grouped by asset type, you get a tree of data with intermediate data
types for the asset types. The leaf nodes in this case would be assets.

```
ShotgunModel(parent, download_thumbs=True, schema_generation=0):
```

**Constructor Parameters** 

* `QObject parent` - Parent Object
* `bool download_thumbs` - Boolean to indicate if this model should attempt
  to download and process thumbnails (via the `image` field) for the downloaded data.
* `int schema_generation` - Indication of which generation of the data format should
  be anticipated from cache files. If you are making any changes to any custom data
  stored on the items managed by the model, you need to increment this number in order
  to invalidate old cache files.
                                        
### Public Methods

These are methods which can be called by external code.    


### sg_model_obj.set_overlay_parent()

If you specify this, a spinner will be popping up whenever
an empty dataset is being processed. The overlay is
also used to display messages.

```
sg_model_obj.set_overlay_parent( parent_widget )
```

**Parameters & Return Value** 

* `QWidget parent_widget` - A QWidget object on top of which any progress overlays will be rendered.



### sg_model_obj.destroy()
    
Call this method prior to destroying this object.
This will ensure all worker threads etc are stopped.
The method does not return a value but it is blocking and may
be slow to execute.

```
sg_model_obj.destroy()
```

### sg_model_obj.item_from_entity()

Returns a QStandardItem based on entity type and entity id.
Returns none if not found.

```
sg_model_obj.item_from_entity( entity_type, entity_id )
```

**Parameters & Return Value** 

* `string entity_type` - Shotgun entity type to look for.
* `int entity_id` - Shotgun entity id to look for.
* **Returns:** `QStandardItem` or `None` if no object could be found.



### sg_model_obj.get_filters()

Returns a list of Shotgun filters representing the given item.

```
sg_model_obj.get_filters( item )
```

**Parameters & Return Value** 

* `QStandardItem item` - One of the QStandardItem model items that is associated with this model.
* **Returns:** standard shotgun filter list to repreent that item.


### sg_model_obj.get_entity_type()

Returns the Shotgun Entity type associated with this model.

```
sg_model_obj.get_entity_type()
```

* **Returns:** String representing a Shotgun entity type.

### Protected methods not meant to be subclassed

These methods are typically called from within the subclass, but they are not meant to be 
subclassed themselves. If you do decide to subclass them, carefully ensure that you call the 
baseclass implementation for correct behaviour.


### sg_model_obj.\_load_data()

This is the main method to use to configure the model. You basically
pass a specific find query to the model and it will start tracking
this particular set of filter and hierarchy parameters.
Any existing data in contained in the model will be cleared.
This method will not call the Shotgun API. If cached data is available,
this will be immediately loaded (this operation is very fast even for 
substantial amounts of data). 
If you want to refresh the data contained in the model (which you typically
want to!), call the `_refresh_data()` method.

```
sg_model_obj._load_data( entity_type, filters, hierarchy, fields, fields, order )
```

**Parameters** 

* `str entity_type` - Shotgun entity type to download
* `str filters` - List of Shotgun filters. Standard Shotgun syntax.
* `str hierarchy` - List of grouping fields. These should be names of Shotgun 
                          fields. If you for example want to create a list of items,
                          the value `["code"]` will be suitable. This will generate a data
                          model which is flat and where each item's default name is the
                          Shotgun name field. If you want to generate a tree where assets
                          are broken down by asset type, you could instead specify
                          `["sg_asset_type", "code"]`. 
* `str fields` - Fields to retrieve from Shotgun (in addition to the ones specified
                          in the hierarchy parameter). Standard Shotgun API syntax. If you 
                          specify None for this parameter, Shotgun will not be called when
                          the _refresh_data() method is being executed.
* `str order` - Order clause for the Shotgun data. Standard Shotgun API syntax.
* **Returns:** True if a cached load was successful and the model was populated, False if
  not.


### sg_model_obj.\_refresh_data()

Rebuilds the data in the model to ensure it is up to date.
This call is asynchronous and will return instantly.
The update will be applied whenever the data from Shotgun is returned.
If the model is empty (no cached data), a spinner is shown. If cached
data is available, the update happens silently in the background.
If data has been added, this will be injected into the existing structure.
In this case, the rest of the model is intact, meaning that also selections 
and other view related states are unaffected.
If data has been modified or deleted, a full rebuild is issued, meaning that
all existing items from the model are removed. This does affect view related 
states such as selection.

```
sg_model_obj._refresh_data()
```


### sg_model_obj.\_show_overlay_pixmap()

Show an overlay status message in the form of a pixmap.
This is for example useful if a particular query doesn't return any results

```
sg_model_obj._show_overlay_pixmap( pixmap )
```

**Parameters & Return Value** 

* `QPixmap pixmap` - QPixmap object containing graphic to show.


### sg_model_obj.\_show_overlay_info_message()

Show an overlay status message.

```
sg_model_obj._show_overlay_info_message( msg )
```

**Parameters & Return Value** 

* `str msg` - Message to display.



### sg_model_obj.\_show_overlay_error_message()

Show an overlay error message.

```
sg_model_obj._show_overlay_error_message( msg )
```

**Parameters & Return Value** 

* `str msg` - Message to display.


### sg_model_obj.\_request_thumbnail_download()

Request that a thumbnail is downloaded for an item. If a thumbnail is successfully
retrieved, either from disk (cached) or via shotgun, the method `_populate_thumbnail()`
will be called. If you want to control exactly how your shotgun thumbnail is 
to appear in the UI, you can subclass this method. For example, you can subclass
this method and perform image composition prior to the image being added to 
the item object.

Note: This is an advanced method which you can use if you want to load thumbnail 
data other than the standard 'image' field. If that's what you need, simply make
sure that you set the `download_thumbs` parameter to true when you create the model
and standard thumbnails will be automatically downloaded. This method is either used
for linked thumb fields or if you want to download thumbnails for external model data
that doesn't come from Shotgun.

```
sg_model_obj._request_thumbnail_download( item, field, url, entity_type, entity_id )
````

**Parameters & Return Value** 

* `QStandardItem item` - StandardItem to request download for.
* `str field` - Shotgun field where the thumbnail is stored. This is typically 'image' but
  can also for example be 'sg_sequence.Sequence.image'.
* `str url` - Thumbnail url as returned by Shotgun
* `str entity_type` - Shotgun entity type
* `int entity_id` - Shotgun entity id






### Protected methods to be implemented by subclasses

These methods are not required to be implemented by deriving classes, but in case you need
to do advanced customization, the below methods provide a lot of flexibility.


### sg_model_obj.\_populate_item()

Whenever an item is constructed, this methods is called. It allows subclasses to intercept
the construction of a QStandardItem and add additional metadata or make other changes
that may be useful. Nothing needs to be returned.
This is typically used if you retrieve additional fields alongside the standard "name" field
and you want to put those into various custom data roles. These custom fields on the item
can later on be picked up by custom (delegate) rendering code in the view.

```
sg_model_obj._populate_item( item, sg_data )
```

**Parameters & Return Value** 

* `QStandardItem item` - QStandardItem that is about to be added to the model. This has been primed
  with the standard settings that the ShotgunModel handles.
* `dict sg_data` - Shotgun data dictionary that was received from Shotgun given the fields and 
  other settings specified in `_load_data()`.



### sg_model_obj.\_populate_default_thumbnail()
        
Called whenever an item is originally born, either because a shotgun query returned it
or because it was loaded as part of a cache load from disk. This method will by default
set up all brand new fresh items with an empty thumbail.
Later on, if the model was instantiated with the `download_thumbs` parameter set to `True`,
the standard 'image' field thumbnail will be automatically downloaded for all items (or
picked up from local cache if possible). When these real thumbnails arrive, the
`_populate_thumbnail()` method will be called.
This method can be useful if you want to control both the visual state of an entity which
does not have a thumbnail in Shotgun and the state before a thumbnail has been downloaded.
        
```
sg_model_obj._populate_default_thumbnail( item )
```

**Parameters & Return Value** 

* `QStandardItem item` - QStandardItem that is about to be added to the model. This has been primed
  with the standard settings that the ShotgunModel handles.



### sg_model_obj.\_populate_thumbnail()

Called whenever the real thumbnail for an item exists on disk. The following 
execution sequence typically happens:

- `QStandardItem` is created, either through a cache load from disk or 
  from a payload coming from the Shogun API.
- After the item has been set up with its associated Shotgun data, 
  `_populate_default_thumbnail()` is called to set up a default thumbnail.
  This will provide an empty thumbnail by default but can be subclassed.
- The model will now start looking for the real thumbail.
  - If the thumbnail is already cached on disk, `_populate_thumbnai()` is
    called very soon.
  - If there isn't a thumbnail associated, `_populate_thumbnail()` will not
    be called.
  - If there isn't a thumbnail cached, the model will asynchronously download
    the thumbnail from Shotgun and then (after some time) call `_populate_thumbnail()`.

This method will be called for standard thumbnails if the model has been 
instantiated with the download_thumbs flag set to be true. It will be called for 
items which are associated with shotgun entities (in a tree data layout, this is typically 
leaf nodes). It will also be called once the data requested via `_request_thumbnail_download()`
arrives.
This method makes it possible to control how the thumbnail is applied and associated
with the item. The default implementation will simply set the thumbnail to be icon
of the item, but this can be altered by subclassing this method.


```
sg_model_obj._populate_thumbnail( item, field, path )
```

**Parameters & Return Value** 

* `QStandardItem item` - QStandardItem which is associated with the given thumbnail
* `string field` - The Shotgun field which the thumbnail is associated with.
* `string path` - A path on disk to the thumbnail. This is a file in jpeg format.

        
        
        
### sg_model_obj.\_before_data_processing()        
        
Called just after data has been retrieved from Shotgun but before any processing
takes place. This makes it possible for deriving classes to perform summaries, 
calculations and other manipulations of the data before it is passed on to the model
class. 
                
```
sg_model_obj._before_data_processing( sg_data_list )
```

**Parameters & Return Value** 

* `list sg_data_list` - list of shotgun dictionaries, as retunrned by the find() call.
* **Returns:** Should return a list of shotgun dictionaries, on the same form as the input.
        


### sg_model_obj.\_load_external_data()

Called whenever the model needs to be rebuilt from scratch. This is called prior 
to any shotgun data is added to the model. This makes it possible for deriving classes
to add custom data to the model in a very flexible fashion. Such data will not be 
cached by the ShotgunModel framework.

```
sg_model_obj._load_external_data()
```

**Parameters & Return Value** 

* **Returns:** A list of `QStandardItem` objects.










# Widget Delegate and Standard Widgets

The widget delegates module makes it easy to create custom UI experiences that are 
using data from the Shotgun Model (or any other QModel). It also contains a set of
standard widgets.

<center>
<img src='widget_overview.png' class='drop-shadow'>
</center>

If you feel that the visuals that you get back from a standard
`QTreeView` or `QListView` are not sufficient for your needs, 
the view utilities provide a collection of tools to help you quickly build
consistent and nice looking user QT Views. These are typically used in conjunction
with the `ShotgunModel` but this is not a requirement.

- The `WidgetDelegate` helper class makes it easy to connect a `QWidget` of
  your choosing with a QT View. The `WidgetDelegate` will use your specified 
  widget when the view is drawn and updated. This allows for full control
  of the visual appearance of any view.
- For consistency reasons we also supply a couple of simple widget classes
  that are meant to be used in conjunction with the `WidgetDelegate`. By
  using these widgets in your code you get the same look and feel as all
  other apps that use the widgets. 


QT allows for customization of cell contents inside of its standard view classes through the use of so called
*delegate* classes, however this can be cumbersome and difficult to get right. In an attempt to simplify the process of 
view customization, the Shotgun Utils framework contains classes for making it easy to plugin in standard `QWidgets`
and use these as "brushes" when QT is drawing its views. You can then quickly produce UI in for example the QT designer,
hook up the data exchange between your model class and the widget in a delegate and quickly have some nice custom 
looking user interfaces! 

<center>
<img src='widget_classes.png' class='drop-shadow'>
</center>

The principle is that you derive a custom delegate class from the `WidgetDelegate` that is contained in the framework.
This class contains for simple methods that you need to implement. As part of this you can also control the flow of 
data from the model into the widget each time it is being drawn, allowing for complex data to be easily passed from 
Shotgun via the model into your widget.

<center>
<img src='widget_overview.png' class='drop-shadow'>
</center>

For consistency, the framework also contains a number of standard widgets. Using these will provide you with a 
consistent looking set of visual components.


The following example shows some of the basic around using this delegate class with the Shotgun Model.

```python

# import the shotgun_model and view modules from the shotgun utils framework
shotgun_model = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_model")
shotgun_view = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_view")


class ExampleDelegate(shotgun_view.WidgetDelegate):
    """
    Shows an example how to use a shotgun_view.ListWidget in a std view.
    """

    def __init__(self, view):
        """
        Constructor
        """
        shotgun_view.WidgetDelegate.__init__(self, view)
        
    def _create_widget(self, parent):
        """
        Returns the widget to be used when creating items
        """
        return shotgun_view.ListWidget(parent)
    
    def _on_before_paint(self, widget, model_index, style_options):
        """
        Called when a cell is being painted.
        """        
        # extract the standard icon associated with the item
        icon = model_index.data(QtCore.Qt.DecorationRole)
        thumb = icon.pixmap(512)
        widget.set_thumbnail(thumb)

        # get the shotgun query data for this model item     
        sg_item = shotgun_model.get_sg_data(model_index)   

        # get values and populate widget
        version_str = "Version %03d" % sg_item.get("version_number")            
        created_str = sg_item.get("created_at")            
        desc_str = sg_item.get("description")        
        author_str = "%s" % sg_item.get("created_by").get("name")
        
        header_str = "<b>%s</b>" % (version_str)
        body_str = "<b>%s</b> &mdash; %s<br><br><small>%s</small>" % (author_str, desc_str, created_str)
        widget.set_text(header_str, body_str)

    def _on_before_selection(self, widget, model_index, style_options):
        """
        Called when a cell is being selected.
        """
        # do std drawing first
        self._on_before_paint(widget, model_index, style_options)        
        widget.set_selected(True)        
            
    def sizeHint(self, style_options, model_index):
        """
        Base the size on the icon size property of the view
        """
        return shotgun_view.ListWidget.calculate_size()
             
```

The next section contains the detailed API reference for the delegate system.




## Class WidgetDelegate API Reference

Convenience wrapper that makes it straight forward to use
widgets inside of delegates.
This class is basically an adapter which lets you connect a 
view (`QAbstractItemView`) with a `QWidget` of choice. This widget
is used to "paint" the view when it is being rendered. 
This class can be used in conjunction with the various widgets found
as part of the framework module (for example list_widget and thumb_widget).
You use this class by subclassing it and implementing the three methods
`_create_widget()`, `_on_before_paint()`, `_on_before_selection()` and `sizeHint()`.

Note! In order for this class to handle selection correctly, it needs to be 
attached to the view *after* the model has been attached. (This is to ensure that it 
is able to obtain the view's selection model correctly.)

**Constructor Parameters** 

* `QWidget view` - The view upon which the delegate should operate.


### delegate_obj.\_create_widget()

This needs to be implemented by any deriving classes.
Should return a `QWidget` that will be used when grid cells are drawn.
        
```
delegate_obj._create_widget( parent )
```

**Parameters & Return Value** 

* `QWidget parent` - QWidget to parent the widget to.
* **Returns:** QWidget that will be used to paint grid cells in the view.
        
        

### delegate_obj.\_on_before_paint()

This needs to be implemented by any deriving classes.
This is called just before a cell is painted. This method should configure values
on the widget (such as labels, thumbnails etc) based on the data contained
in the model index parameter which is being passed.
        
```
delegate_obj._on_before_paint( widget, model_index, style_options )
```

**Parameters & Return Value** 

* `QWidget widget` - The QWidget (constructed in `_create_widget()`) which will 
  be used to paint the cell.
* `QModelIndex index` - QModelIndex object representing the data of the object that is about to be drawn.
* `QStyleOptionViewItem style_options` - QStyleOptionViewItem object containing specifics about the 
  view related state of the cell.
        
        


### delegate_obj.\_on_before_selection()

This needs to be implemented by any deriving classes.
This method is called just before a cell is selected. This method should 
configure values on the widget (such as labels, thumbnails etc) based on the 
data contained in the model index parameter which is being passed.


```
delegate_obj._on_before_selection( widget, model_index, style_options )
```

**Parameters & Return Value**

* `QWidget widget` - The QWidget (constructed in `_create_widget()`) which will 
  be used to paint the cell.
* `QModelIndex index` - QModelIndex object representing the data of the object that is about to be drawn.
* `QStyleOptionViewItem style_options` - QStyleOptionViewItem object containing specifics about the 
  view related state of the cell.









## Class ListWidget and ThumbWidget API Reference

The `ListWidget` and `ThumbWidget` classes are simple standard building blocks that you can use in your views to 
present lists with thumbnails and action menus. They are suitable for horizontally scrolling
collections of tiems such as Shots, Assets or Notes.

## widget_obj.set_actions()

Adds a list of `QActions` to add to the actions menu for this widget.

```
widget_obj.set_actions( actions )
```

**Parameters & Return Value**

* `list actions` - List of QActions to be added to this widget's action menu


## widget_obj.set_selected()

Adjust the style sheet to indicate selection or not

```
widget_obj.set_selected( selected )
```

**Parameters & Return Value**

* `bool selected` - Indicates if the widget should appear to be selected or not.

## widget_obj.set_thumbnail()

Assign a thumbnail to the widget. The pixmap must be 100x100 or it will appear squeezed.

```
widget_obj.set_thumbnail( pixmap )
```

**Parameters & Return Value**

* `QPixmap pixmap` - Icon to assign.


## widget_obj.set_text()

Populates the widget text

```
widget_obj.set_text( header, body )
```

**Parameters & Return Value**

* `str header` - Header text
* `str body` - Body text


## widget_obj.calculate_size()

Returns the size suitable for this widget.

```
widget_obj.calculate_size()
```

**Parameters & Return Value**

* **Returns:** QSize value.



# Help Popup Window

<center>
<img src='help_overview.png' class='drop-shadow'>
</center>

The help popup is a window which presents a series of help images to the user,
typically displayed at startup to help introduce new feature or a new application
to a user. The information is presented as an interactive slide show where the user
can easily navigate between sides.

<center>
<img src='help_aspects.png' class='drop-shadow'>
</center>

You simply provide it with a list of transparent bitmaps sized 650x400 and it will
create a slideshow with animated transitions and a link to the bundle's associated
documentation (retrieved from the manifest).

The `help_screen` module contains a single method that takes care of everything.
Simply create the number of 650x400 images that you want and export them as transparent
pngs and ensure that the background is transparent (this is not a strict requirement,
but it will most likely look strange with a non-transparent background). Add the 
images to the QT resource section of your app and then execute the following code
to launch the help screen:

```python

# example of how the help screen can be used within your app code

# import the module - note that this is using the special
# import_framework code so it won't work outside an app
help_screen = sgtk.platform.import_framework("tk-framework-shotgunutils", "help_screen")

# generate pixmaps of the help screen resources we want to display
help_pix = [ QtGui.QPixmap(":/res/help_1.png"), 
             QtGui.QPixmap(":/res/help_2.png"), 
             QtGui.QPixmap(":/res/help_3.png"),
             QtGui.QPixmap(":/res/help_4.png") ] 

# get the current app object
app = sgtk.platform.current_bundle()

# get the current QT UI window 
window = current_dialog_object.window()

# and present the help screen. This is a non-blocking call 
# and the application flow will continue
help_screen.show_help_screen(self.window(), app, help_pix)

```





# Settings module

The settings module makes it easy to store things like user preferences, app related state etc.
For example, if you want your app to remember the state of a checkbox across sessions, you can
use the settings module to store this value. Adding persisting settings to an app can quickly
drastically improve the user experience at a very low cost.

This settings module wraps around `QSettings`. This means that the settings data will be stored
on your local machine and that they are for the current user only. If you need to share a preference
or setting between multiple users, this module is most likely *not* the right one to use.

Settings can have different scope. This indicates how the setting should be shared between 
instances of apps, shotgun setups etc. Please note that the setting is still per-user and per-machine,
so if it is scoped to be "global", it means that it will be shared across all different apps, engines,
configurations, projects and shotgun sites for the current user on their local machine.

- `SCOPE_GLOBAL` - No restriction.
- `SCOPE_SITE` - Settings are per Shotgun site.
- `SCOPE_PROJECT` - Settings are per Shotgun project.
- `SCOPE_CONFIG` - Settings are per Shotgun Pipeline Configuration.
- `SCOPE_INSTANCE` - Settings are per app or engine instance. For example, if your app
  contains a set of filters, and you want these to be remembered across sessions, you would
  typically use this scope. Each instance of the app will remember its own filters, so when you
  run it in the asset environment, one set of filters are remembered, when you run it in the shot
  environment, another set of filters etc.
- `SCOPE_ENGINE` - One setting per engine. This makes it possible to store one set of preferences
  for apps running in Photoshop, Maya, Nuke etc. This makes it possible to for example store a setting
  that remembers if a "welcome screen" for your app has been displayed - so that it is only displayed 
  once in Maya, once in Nuke etc.

```python

# example of how the settings module can be used within your app code
# import the module - note that this is using the special
# import_framework code so it won't work outside an app
settings = sgtk.platform.import_framework("tk-framework-shotgunutils", "settings")

# typically in the constructor of your main dialog or in the app, create a settings object:
self._settings_manager = settings.UserSettings(sgtk.platform.current_bundle())

# the settings system will handle serialization and management of data types
# so you can pass simple types such as strings, ints and lists and dicts of these.
#
# retrieve a settings value and default to a value if no settings was found
scale_val = self._settings_manager.retrieve("thumb_size_scale", 140)

# or store the same value
self._settings_manager.store("thumb_size_scale", 140)

# by default, things are scoped with `SCOPE_GLOBAL`. 
# If you want to specify another scope, add a scope parameter.

# Fetch a prefeence with a specific scope
ui_launched = self._settings_manager.retrieve("ui_launched", False, self._settings_manager.SCOPE_ENGINE)

# And store a preference with a specific scope
self._settings_manager.store("ui_launched", True, self._settings_manager.SCOPE_ENGINE)

```



# Progress Overlay

<center>
<img src='overlay_overview.png' class='drop-shadow'>
</center>

The progress overlay module provides a standardized progress overlay widget which 
can easily be placed on top of any other QWidget to indicate that work is happening
and potentially report messages back to the user. 

<center>
<img src='overlay_overview.png' class='drop-shadow'>
</center>

Once you have instantiated and 
placed it on top of another widget, you can execute various methods to control its state.


```python

# example of how the overlay can be used within your app code

# import the module - note that this is using the special
# import_framework code so it won't work outside an app
overlay = sgtk.platform.import_framework("tk-framework-shotgunutils", "overlay_widget") 

# now inside your app constructor, create an overlay and parent it to something
self._overlay = overlay.ShotgunOverlayWidget(my_widget)

# now you can use the overlay to report things to the user
try:
   self._overlay.start_spin()
   run_some_code_here()
except Exception, e:
   self._overlay.show_error_message("An error was reported: %s" % e)
finally:
   self._overlay.hide()
```

Please note that the example above is crude and for heavy computational work we recommend
an asynchronous appraoch with a worker thread for better UI responsiveness.

## API Reference

### ShotgunOverlayWidget Constructor

```
ShotgunOverlayWidget(parent)
```

**Constructor Parameters** 

* `QWidget parent` - Parent object.
                                        

### overlay_obj.start_spin()

Show a spinner animation.

```
overlay_obj.start_spin()
```

**Parameters & Return Value** 

* `QWidget parent_widget` - A QWidget object on top of which any progress overlays will be rendered.



### overlay_obj.show_error_message()

Display an error message centered on the overlay.

```
overlay_obj.show_error_message(msg)
```

**Parameters & Return Value** 

* `str msg` - Error message to display


### overlay_obj.show_message()

Display a message centered on the overlay.

```
overlay_obj.show_message(msg)
```

**Parameters & Return Value** 

* `str msg` - Message to display


### overlay_obj.show_message_pixmap()

Display a pixmap centered on the overlay

```
overlay_obj.show_message_pixmap(pixmap)
```

**Parameters & Return Value** 

* `QPixmap pixmap` - Pixmap to display

### overlay_obj.hide()

Hides the overlay.

```
overlay_obj.hide(hide_errors=True)
```

**Parameters & Return Value** 

* `bool hide_errors` - If this flag is set to false, the hide operation will only
  hide the overlay in case no errors have been reported.
   

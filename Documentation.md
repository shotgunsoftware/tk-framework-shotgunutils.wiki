# Introduction

The Shotgun Utils Framework makes it easy and fun to build consistent looking, fast loading UIs for Shotgun Data!
It a collection of utilities to make it easier to handle the data transport as well as the rendering of data.
In summary, it consists of the following sections:

## Shotgun Data Model

Inside the `shotgun_model` module you'll find the `ShotgunModel` class which 
is a QT Model class (deriving from `QStandardItemModel`) which makes it easy to hook up a particular Shotgun
query to a view container in QT. This makes it easy to show a list of 
shotgun objects in a UI. The model is cached and responsive and loads
data in the background for a snappy user experience.


## Shotgun View Utilities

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



# Shotgun Model

The Shotgun Model is a custom QT Model specialized for Shotgun Queries. It uses a disk based cache
and runs queries asynchronously to Shotgun in the background for performance. In a nutshell, you 
derive your own model class from it, set up a query, and then hook up your model to a QT View which
will draw the data. The class contains several callbacks and allows for extensive customization, yet
tries to shadow and encapuslate a lot of the tedious details. 

<center>
<img src='model_overview.png' class='drop-shadow'>
</center>

A hello world style example would look something like this, assuming this code is inside a
toolkit app:

```python

# Import the shotgun_model module from the shotgun utils framework
shotgun_model = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_model") 
# Set up alias
ShotgunModel = shotgun_model.ShotgunModel 

# Create our own model class to show all assets grouped by asset type 
class SgAssetModel(ShotgunModel):
    
    def __init__(self, parent, overlay_parent_widget):
        """
        Constructor
        """
        # we pass in the standard parent to the model. In addition to this we pass
        # an overlay parent widget. The model will place a spinner on top of this 
        # whenever it is loading data.
        ShotgunModel.__init__(self, parent, overlay_parent_widget, download_thumbs=True)
        
        # now set up the query we want to make. These are standard shotgun API find parameters
        entity_type = "Asset"        
        fields = ["code", "description"]
        order = []
        filters = []
        
        # set up how we want to group the return data. In our case, we want to have it 
        # grouped by asset type 
        grouping = ["sg_asset_type", "code"]
        
        # tell the model to set itself up
        self._load_data(entity_type, filters, grouping, fields, order)
        
        # and tell it to asynchronously update data from shotgun
        self._refresh_data()
    
```

Now that we have a model, we can hook it up to a treeview:

```python
# Create a standard QT Tree View
view = QtGui.QTreeView(parent_obj)

# Set up our data backend
model = SgAssetModel(self, view)

# Tell the view to pull data from the model
view.setModel(model)

```

The above code will create a standard QT treeview of all assets in Shotgun. 






# Class ShotgunModel API Reference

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

**Constructor Parameters** 

* `QObject` **parent** - Parent Object
* `QWidget` **overlay_parent_widget** - A QWidget object on top of which any progress
  overlays will be rendered.
* `bool` **download_thumbs** - Boolean to indicate if this model should attempt
  to download and process thumbnails for the downloaded data.
                                        
## Public Methods

These are methods which can be called by external code.    

### destroy()
    
Call this method prior to destroying this object.
This will ensure all worker threads etc are stopped.
The method does not return a value but it is blocking and may
be slow to execute.

sg_model_obj.destroy()


### item_from_entity()

Returns a QStandardItem based on entity type and entity id.
Returns none if not found.

`QStandardItem` sg_model_obj.item_from_entity( `string` **entity_type**, `int` **entity_id** )

**Parameters & Return Value** 

* `string` **entity_type** - Shotgun entity type to look for.
* `int` **entity_id** - Shotgun entity id to look for.
* **Returns:** `QStandardItem` or `None` if no object could be found.



### get_filters()

Returns a list of Shotgun filters representing the given item.

`list` sg_model_obj.get_filters( `QStandardItem` **item** )

**Parameters & Return Value** 

* `QStandardItem` **item** - One of the QStandardItem model items that is associated with this model.
* **Returns:** standard shotgun filter list to repreent that item.


### get_entity_type()

Returns the Shotgun Entity type associated with this model.

`str` sg_model_obj.get_entity_type()



## Protected methods not meant to be subclassed

These methods are typically called from within the subclass, but they are not meant to be 
subclassed themselves. If you do decide to subclass them, carefully ensure that you call the 
baseclass implementation for correct behaviour.


### _load_data()

This is the main method to use to configure the model. You basically
pass a specific find query to the model and it will start tracking
this particular set of filter and hierarchy parameters.

Any existing data in contained in the model will be cleared.

This method will not call the Shotgun API. If cached data is available,
this will be immediately loaded (this operation is very fast even for 
substantial amounts of data). 

If you want to refresh the data contained in the model (which you typically
want to!), call the _refresh_data() method.

sg_model_obj._load_data( `string` **entity_type**, `list` **filters**, `list` **hierarchy**, `list` **fields**, `list` **fields**, `list` **order** )


**Parameters** 

* `string` **entity_type** - Shotgun entity type to download
* `string` **filters** - List of Shotgun filters. Standard Shotgun syntax.
* `string` **hierarchy** - List of grouping fields. These should be names of Shotgun 
                          fields. If you for example want to create a list of items,
                          the value `["code"]` will be suitable. This will generate a data
                          model which is flat and where each item's default name is the
                          Shotgun name field. If you want to generate a tree where assets
                          are broken down by asset type, you could instead specify
                          `["sg_asset_type", "code"]`. 
* `string` **fields** - Fields to retrieve from Shotgun (in addition to the ones specified
                          in the hierarchy parameter). Standard Shotgun API syntax. If you 
                          specify None for this parameter, Shotgun will not be called when
                          the _refresh_data() method is being executed.
* `string` **order** - Order clause for the Shotgun data. Standard Shotgun API syntax.


### _refresh_data

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.


    def _refresh_data(self):
        """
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
        """


### _show_overlay_pixmap

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.


    def _show_overlay_pixmap(self, pixmap):
        """
        Show an overlay status message in the form of a pixmap.
        This is for example useful if a particular query doesn't return any results
        
        :param pixmap: QPixmap object containing graphic to show.
        """


### _show_overlay_info_message

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.

    def _show_overlay_info_message(self, msg):
        """
        Show an overlay status message.
        
        :param msg: message to display
        """

### _show_overlay_error_message

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.
        
    def _show_overlay_error_message(self, msg):
        """
        Show an overlay error message.
        
        :param msg: error message to display
        """

### _request_thumbnail_download

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.

    def _request_thumbnail_download(self, item, field, url, entity_type, entity_id):
        """
        Request that a thumbnail is downloaded for an item. If a thumbnail is successfully
        retrieved, either from disk (cached) or via shotgun, the method _populate_thumbnail()
        will be called. If you want to control exactly how your shotgun thumbnail is 
        to appear in the UI, you can subclass this method. For example, you can subclass
        this method and perform image composition prior to the image being added to 
        the item object.
        
        Note: This is an advanced method which you can use if you want to load thumbnail 
        data other than the standard 'image' field. If that's what you need, simply make
        sure that you set the download_thumbs parameter to true when you create the model
        and standard thumbnails will be automatically downloaded. This method is either used
        for linked thumb fields or if you want to download thumbnails for external model data
        that doesn't come from Shotgun.
        
        :param item: QStandardItem which belongs to this model
        :param field: Shotgun field where the thumbnail is stored. This is typically 'image' but
                      can also for example be 'sg_sequence.Sequence.image'.
        :param url: thumbnail url
        :param entity_type: Shotgun entity type
        :param entity_id: Shotgun entity id 
        """





## Protected methods to be implemented by subclasses


### _populate_item()

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.


    def _populate_item(self, item, sg_data):
        """
        Whenever an item is constructed, this methods is called. It allows subclasses to intercept
        the construction of a QStandardItem and add additional metadata or make other changes
        that may be useful. Nothing needs to be returned.
        
        This is typically used if you retrieve additional fields alongside the standard "name" field
        and you want to put those into various custom data roles. These custom fields on the item
        can later on be picked up by custom (delegate) rendering code in the view.
        
        :param item: QStandardItem that is about to be added to the model. This has been primed
                     with the standard settings that the ShotgunModel handles.
        :param sg_data: Shotgun data dictionary that was received from Shotgun given the fields
                        and other settings specified in _load_data()
        """


### _populate_default_thumbnail()
        
        
`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.
        
    def _populate_default_thumbnail(self, item):
        """
        Called whenever an item is originally born, either because a shotgun query returned it
        or because it was loaded as part of a cache load from disk. This method will by default
        set up all brand new fresh items with an empty thumbail.
        
        Later on, if the model was instantiated with the download_thumbs parameter set to True,
        the standard 'image' field thumbnail will be automatically downloaded for all items (or
        picked up from local cache if possible). When these real thumbnails arrive, the
        _populate_thumbnail() method will be called.
        
        This method can be useful if you want to control both the visual state of an entity which
        does not have a thumbnail in Shotgun and the state before a thumbnail has been downloaded.
        
        :param item: QStandardItem that is about to be added to the model. This has been primed
                     with the standard settings that the ShotgunModel handles.        
        """
        # the default implementation ensures that the icon is cleared
        # this is because when the items are serialized to disk, they seem
        # to store a low res version of the icons, so if the icon isn't cleared
        # it usually shows up as a not-very-looking low res version of the real
        # thumbnail.
        item.setIcon(QtGui.QIcon())

### _populate_thumbnail()

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.

    def _populate_thumbnail(self, item, field, path):
        """
        Called whenever the real thumbnail for an item exists on disk. The following 
        execution sequence typically happens:
        
        - QStandardItem is created, either through a cache load from disk or 
          from a payload coming from the Shogun API.
        - After the item has been set up with its associated Shotgun data, 
          _populate_default_thumbnail() is called to set up a default thumbnail.
          This will provide an empty thumbnail by default but can be subclassed.
        - The model will now start looking for the real thumbail.
          - If the thumbnail is already cached on disk, _populate_thumbnai() is
            called very soon.
          - If there isn't a thumbnail associated, _populate_thumbnail() will not
            be called.
          - If there isn't a thumbnail cached, the model will asynchronously download
            the thumbnail from Shotgun and then (after some time) call _populate_thumbnail().
        
        This method will be called for standard thumbnails if the model has been 
        instantiated with the download_thumbs flag set to be true. It will be called for 
        items which are associated with shotgun entities (in a tree data layout, this is typically 
        leaf nodes). It will also be called once the data requested via _request_thumbnail_download()
        arrives.
        
        This method makes it possible to control how the thumbnail is applied and associated
        with the item. The default implementation will simply set the thumbnail to be icon
        of the item, but this can be altered by subclassing this method.
        
        :param item: QStandardItem which is associated with the given thumbnail
        :param field: The Shotgun field which the thumbnail is associated with.
        :param path: A path on disk to the thumbnail. This is a file in jpeg format.
        """
        # the default implementation sets the icon
        thumb = QtGui.QPixmap(path)
        item.setIcon(thumb)
        
### _before_data_processing()        
        
        
`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.
        
    def _before_data_processing(self, sg_data_list):
        """
        Called just after data has been retrieved from Shotgun but before any processing
        takes place. This makes it possible for deriving classes to perform summaries, 
        calculations and other manipulations of the data before it is passed on to the model
        class. 
        
        :param sg_data_list: list of shotgun dictionaries, as retunrned by the find() call.
        :returns: should return a list of shotgun dictionaries, on the same form as the input.
        """
        # default implementation is a passthrough
        return sg_data_list

### _load_external_data()

`Template` sg_model_obj.template_from_path( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** - The file path to try to find a template for.
* **Returns:** a Template Object.
* **Returns:** `None` if no object could be found.


    def _load_external_data(self):
        """
        Called whenever the model needs to be rebuilt from scratch. This is called prior 
        to any shotgun data is added to the model. This makes it possible for deriving classes
        to add custom data to the model in a very flexible fashion. Such data will not be 
        cached by the ShotgunModel framework.
        
        :returns: list of QStandardItems
        """
        pass










# Widget Delegate and Standard Widgets

## Introduction

<center>
<img src='delegate_overview.png' class='drop-shadow'>
</center>

## API Reference


## Examples



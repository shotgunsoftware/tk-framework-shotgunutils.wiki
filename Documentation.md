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

## Introduction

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
        fields=["code", "sg_description"]
        order=[]
        filters = []
        
        # set up how we want to group the return data. In our case, we want to have it 
        # grouped by asset type 
        grouping = ["sg_asset_type", "code"]
        
        # tell the model to set itself up
        self._load_data("Status", [], ["code"], fields, order)
        
        # and tell it to asynchronously update data from shotgun
        self._refresh_data()
    
```

Now that we have a model, we can hook it up to a treeview:

```
# 
view = QtGui.QTreeView(parent_obj)

# set up data backend
model = SgAssetModel(self, view)

# tell the model to pull data from the view
view.setModel(model)

```

The above code will create a standard QT treeview of all assets in Shotgun. 

## API Reference






# Widget Delegate and Standard Widgets

## Introduction

<center>
<img src='delegate_overview.png' class='drop-shadow'>
</center>

## API Reference


## Examples



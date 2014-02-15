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

<center>
<img src='model_overview.png' class='drop-shadow'>
</center>

## API Reference



## Examples




# Widget Delegate and Standard Widgets

## Introduction

<center>
<img src='delegate_overview.png' class='drop-shadow'>
</center>

## API Reference


## Examples



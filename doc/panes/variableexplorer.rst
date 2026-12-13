.. _panes-variables:

#################
Variable Explorer
#################

The **Variable Explorer** allows you to interactively browse and manage the data and objects created by your code.

.. video:: /images/variable_explorer/variable-explorer-execution.webm
   :loop:
   :alt: Spyder Variable Explorer execution with a variable of type list

It shows the namespace contents (including all global objects, variables, class instances and more) of the currently selected :ref:`panes-console` session, and allows you to add, remove, and edit their values through a variety of GUI-based editors.

.. image:: /images/variable_explorer/variable-explorer-standard.webp
   :alt: Spyder Variable Explorer, with a list of variables and their contents

The Variable Explorer gives you information on the name, size, type and value of each object.
To modify a scalar variable, like an number, string or boolean, simply double click it in the pane and type its new value.
For other objects, like collections, arrays and DataFrames, double-click them to open one of the :ref:`panes-variables-viewers`.

.. video:: /images/variable_explorer/variable-explorer-modifying.webm
   :loop:
   :alt: Spyder Variable Explorer modifying value of a variable



.. _panes-variables-viewers:

==============
Object viewers
==============

The :guilabel:`Variable Explorer` offers built in support for viewing and editing lists, strings, dictionaries, NumPy arrays, Pandas DataFrames, Series and more; as well as being able to plot and visualize them with one click.

Every viewer has a refresh button, which updates the displayed object to the current value of the variable in the Console if it has changed in the meantime.
Click any column to sort the table by it in ascending or descending order, and if the object is editable you can double-click any cell to change its value, which will open a new viewer if that object isn't a basic scalar data type (e.g. ``int``, ``float``, ``string``).


.. video:: /images/variable_explorer/variable-explorer-common-functions.webm
   :loop:
   :alt: Variable Explorer displaying common functions

.. _panes-variables-viewers-str:

Strings
~~~~~~~

When a string variable is longer than forty characters, you can double-click it to see its value in a text editor to modify it more easily.

.. image:: /images/variable_explorer/variable-explorer-text-long.webp
   :width: 500
   :alt: Variable Explorer text editor, displaying a long string in a window


.. _panes-variables-viewers-dict:

Dictionaries
~~~~~~~~~~~~

Double-clicking on dictionaries will show a viewer displaying each of its keys with its associated value.
The Toolbar buttons allow you to insert, duplicate and remove individual key-value pairs and adjust the row and column width, as well as view the dictionary as a generic object.

.. video:: /images/variable_explorer/variable-explorer-dictionary.webm
   :loop:
   :alt: Dictionary editor displaying keys and their types, sizes, and values


.. _panes-variables-viewers-list:

Lists
~~~~~

For lists, the main Variable Explorer pane displays a preview of the first ten values.
To see them all, double click the list to open a viewer that will display the index, type, size and value of each element of the list.
Just like dictionaries, you can double-click values to edit them, and use the toolbar to insert, duplicate or delete elements, along with options to resize and open in the object explorer.

.. video:: /images/variable_explorer/variable-explorer-list.webm
   :loop:
   :alt: List editor displaying a list, showing one being edited


.. _panes-variables-viewers-array:

NumPy arrays
~~~~~~~~~~~~

Like lists, for NumPy arrays the Variable Explorer shows a preview of their values.
Double-clicking them will open a viewer displaying the array values in a "heat map", with each value in a grid cell colored based on its numeric quantity.
You can deactivate this by selecting the :guilabel:`Use default background color` option in the :guilabel:`Display options` dialog under the viewer options ("hamburger") menu in the top right.
To improve performance, the background heatmap will be turned off automatically if the array is very large.

.. image:: /images/variable_explorer/variable-explorer-heat-map.webp
   :alt: Array editor array, displaying a "heatmap" of its values

You can manually adjust the size of the rows and columns of the array by expanding or contracting their headers.
Clicking the resize button on the right of the dialog toolbar will set the widths automatically.

.. video:: /images/variable_explorer/variable-explorer-resize.webm
   :loop:
   :alt: Array editor with a 2D int array, showing resizing of columns

If supported by the datatype, you can also change the format of the array's values, choosing the number of decimals that you want the array to display.
For this, enter the desired format string (using Python's standard `format specification mini-language <format specification mini-language_>`__) under :guilabel:`Formatting` in the :guilabel:`Display options` dialog under the viewer options ("hamburger") menu in the top right.

.. _format specification mini-language: https://docs.python.org/3/library/string.html#format-specification-mini-language

.. video:: /images/variable_explorer/variable-explorer-formatting.webm
   :loop:
   :alt: Array editor with a 2D float array, showing formatting of values


.. _panes-variables-viewers-dataframe:

DataFrames
~~~~~~~~~~

DataFrames, like :ref:`panes-variables-viewers-array`, display in a viewer where you can change the format, resize the rows and columns either manually or automatically and show or hide "heatmap" colors, with an added option for making the heatmap global or per-column.

.. image:: /images/variable_explorer/variable-explorer-dataframe.webp
   :alt: Dataframe editor showing data frame "heatmap"

Additionally, toolbar buttons allow inserting, duplicating or deleting both rows and columns, and plotting a histogram of the selected columns.

.. video:: /images/variable_explorer/variable-explorer-dataframe-actions.webm
   :loop:
   :alt: Dataframe editor showing inserting, duplicating and deleting rows and columns, and plotting a histogram of the selected columns

The Variable Explorer has MultiIndex support in its DataFrame inspector, including for multi-level and multi-dimensional indices.

.. image:: /images/variable_explorer/variable-explorer-multi-index.webp
   :alt: Dataframe editor showing multi-index support



.. _panes-variables-options:

============
Options menu
============

The options ("hamburger") menu in the top right of the Variable Explorer pane allows you filter the objects shown by a number of different criteria, which can be toggled on and off with the filter button to the right of the toolbar.

.. video:: /images/variable_explorer/variable-explorer-menu.webm
   :loop:
   :alt: Spyder Variable Explorer, with options menu

It also allows you to display the min and max of NumPy arrays instead of a preview of their values.

.. image:: /images/variable_explorer/variable-explorer-array-min-max.webp
   :width: 500
   :alt: Variable Explorer showing max and min values of numpy array



.. _panes-variables-toolbar:
.. _panes-variables-import-export:

===============
Toolbar buttons
===============

The Variable Explorer's toolbar includes several useful features to import, export and manage variables and data.
The :guilabel:`Import data` button can be used to load a variety of types of data files, including JOSN, NumPy, Matlab, CSV, images, Python pickles and HDF5.
The :guilabel:`Save data` and :guilabel:`Save data as` buttons allows saving the current session as a ``.spydata`` file, which can be loaded later with the :guilabel:`Import data` button to restore the saved variables to your active session.

.. video:: /images/variable_explorer/variable-explorer-import-data.webm
   :loop:
   :alt: Variable Explorer showing how to save and import data

.. warning::

   You should **not** load any ``.spydata`` file from any source you don't fully trust (ideally, only those files you've saved yourself).
   Like with any `Python pickle <Python pickle_>`__, it is inherently not secure against malicious code, as it can load any Python object and can execute arbitrary code on your machine.
   Additionally, it is not guaranteed to work reliably across all Python environments other than the one it was created in, so it should be only used as a local persistence format, not for interchange.

.. _Python pickle: https://docs.python.org/3/library/pickle.html

The :guilabel:`Remove all variables` button clears the whole console namespace, including objects hidden by filters such as :guilabel:`Exclude callables and modules`.
The search button allows finding objects by name or type.

.. video:: /images/variable_explorer/variable-explorer-search.webm
   :loop:
   :alt: Variable Explorer showing how to search variables

Finally, the refresh updates the Variable Explorer's contents to show the current state of the code running in the :ref:`panes-console`.

.. video:: /images/variable_explorer/variable-explorer-refresh.webm
   :loop:
   :alt: Variable Explorer showing how to refresh the contents

.. _panes-variables-advanced:

======================
Advanced functionality
======================

The context menu, available by right-clicking any variable, provides numerous additional options to interact with objects of various types.
These include renaming, removing or editing existing variables, as well as a :guilabel:`Duplicate` option to create a new copy of one of them under a new name.

.. video:: /images/variable_explorer/variable-explorer-duplicate.webm
   :loop:
   :alt: Variable Explorer showing duplicating a variable

Furthermore, you can copy and paste the value of a variable, saving it in the Variable Explorer with any name that you choose.
This allows you to change the type of the variable that you are pasting which can be very useful, allowing you to, for example, easily copy the elements of a list into an array.

.. video:: /images/variable_explorer/variable-explorer-copy-paste.webm
   :loop:
   :alt: Variable Explorer showing copying list into array

Additionally, you can create an object from scratch directly in the Variable Explorer with the :guilabel:`Insert` option, which allows you to type the key and the value for the item that you want to insert.
This feature also allows you to create a new key in a dictionary, a new element in a list, and much more.

.. video:: /images/variable_explorer/variable-explorer-insert.webm
   :loop:
   :alt: Variable Explorer showing insertion of a new variable

For lists and NumPy arrays, more advanced options are available, including generating plots and histograms of their values appropriate to their type and dimensions.

.. video:: /images/variable_explorer/variable-explorer-histogram-plot.webm
   :loop:
   :alt: Plot window showing a plot, generated via the previous options

You can save an array to a ``.npy`` file by clicking the appropriate option, which can later be loaded in the Variable Explorer via :guilabel:`Import data` or in your code via ``numpy.load()``.

.. video:: /images/variable_explorer/variable-explorer-contextmenu-array.webm
   :loop:
   :alt: Context menu for an int array, with the Show image option selected

For two-dimensional arrays, you can also display them as images, treating their values as RGB colors. For this, Spyder uses Matplotlib's colormaps, which can be `easily changed to match your preferences <easily changed to match your preferences_>`__.

.. _easily changed to match your preferences: https://matplotlib.org/3.1.0/tutorials/colors/colormaps.html

.. video:: /images/variable_explorer/variable-explorer-show-image.webm
   :loop:
   :alt: Interactive image based on the array's data

Finally, there is a context-menu action to open any object using the Object Explorer even if they already have a builtin viewer (DataFrames, arrays, etc), allowing for deeper inspection of the inner workings of these data types.

.. image:: /images/variable_explorer/variable-explorer-object-explorer.webp
   :alt: Object explorer showing DataFrame



.. _panes-variables-related:

=============
Related panes
=============

* :ref:`panes-debugger`
* :ref:`panes-console`

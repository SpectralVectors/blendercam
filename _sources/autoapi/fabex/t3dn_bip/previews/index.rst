fabex.t3dn_bip.previews
=======================

.. py:module:: fabex.t3dn_bip.previews


Classes
-------

.. autoapisummary::

   fabex.t3dn_bip.previews.ImagePreviewCollection


Functions
---------

.. autoapisummary::

   fabex.t3dn_bip.previews.new
   fabex.t3dn_bip.previews.remove


Module Contents
---------------

.. py:class:: ImagePreviewCollection(max_size: tuple = (128, 128), lazy_load: bool = True)

   Dictionary-like class of previews.


   .. py:attribute:: _collection


   .. py:attribute:: _max_size
      :value: (128, 128)



   .. py:attribute:: _lazy_load
      :value: True



   .. py:method:: __len__() -> int

      Return the amount of previews in the collection.



   .. py:method:: __iter__() -> Iterator[str]

      Return an iterator for the names in the collection.



   .. py:method:: __contains__(key) -> bool

      Return whether preview name is in collection.



   .. py:method:: __getitem__(key) -> bpy.types.ImagePreview

      Return preview with the given name.



   .. py:method:: pop(key: str) -> bpy.types.ImagePreview

      Remove preview with the given name and return it.



   .. py:method:: get(key: str, default=None) -> bpy.types.ImagePreview

      Return preview with the given name, or default.



   .. py:method:: keys() -> KeysView[str]

      Return preview names.



   .. py:method:: values() -> ValuesView[bpy.types.ImagePreview]

      Return previews.



   .. py:method:: items() -> ItemsView[str, bpy.types.ImagePreview]

      Return pairs of name and preview.



   .. py:method:: new_safe(name: str) -> bpy.types.ImagePreview

      Generate a new empty preview or return existing.



   .. py:method:: new(name: str) -> bpy.types.ImagePreview

      Generate a new empty preview.



   .. py:method:: load_safe(name: str, filepath: str, filetype: str) -> bpy.types.ImagePreview

      Generate a new preview from the given filepath or return existing.



   .. py:method:: load(name: str, filepath: str, filetype: str) -> bpy.types.ImagePreview

      Generate a new preview from the given filepath.



   .. py:method:: _load_fallback(name: str, filepath: str, filetype: str) -> bpy.types.ImagePreview

      Load preview using Blender's standard method.



   .. py:method:: _load_eager(name: str, filepath: str) -> bpy.types.ImagePreview

      Load image contents from file and load preview.



   .. py:method:: clear()

      Clear all previews.



   .. py:method:: close()

      Close the collection and clear all previews.



   .. py:method:: _get_abort_signal() -> threading.Event

      Get the abort signal, make one if necesssary.



   .. py:method:: _set_abort_signal()

      Set the abort signal, then remove the reference.



.. py:function:: new(max_size: tuple = (128, 128), lazy_load: bool = True) -> ImagePreviewCollection

   Return a new preview collection.


.. py:function:: remove(collection: ImagePreviewCollection)

   Remove the specified preview collection.



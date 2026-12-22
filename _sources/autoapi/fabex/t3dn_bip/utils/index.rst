fabex.t3dn_bip.utils
====================

.. py:module:: fabex.t3dn_bip.utils


Attributes
----------

.. autoapisummary::

   fabex.t3dn_bip.utils.USER_SITE
   fabex.t3dn_bip.utils.Image


Functions
---------

.. autoapisummary::

   fabex.t3dn_bip.utils._import_pillow
   fabex.t3dn_bip.utils.support_pillow
   fabex.t3dn_bip.utils.install_pillow
   fabex.t3dn_bip.utils.can_load
   fabex.t3dn_bip.utils.load_file
   fabex.t3dn_bip.utils._should_resize
   fabex.t3dn_bip.utils._resize_image
   fabex.t3dn_bip.utils.tag_redraw


Module Contents
---------------

.. py:data:: USER_SITE
   :value: None


.. py:data:: Image
   :value: None


.. py:function:: _import_pillow()

   Import Pillow and test which formats are supported.


.. py:function:: support_pillow() -> bool

   Check whether Pillow is installed.


.. py:function:: install_pillow() -> bool

   Install Pillow and import the Image module.


.. py:function:: can_load(filepath: str) -> bool

   Return whether an image can be loaded.


.. py:function:: load_file(filepath: str, max_size: tuple) -> dict

   Load image preview data from file.

   :param filepath: The input file path.
   :param max_size: Scale images above this size down.

   :returns: A dictionary with icon_size, icon_pixels, image_size, image_pixels.

   :raises AssertionError: If pixel data type is not 32 bit.
   :raises AssertionError: If pixel count does not match size.
   :raises ValueError: If file is not BIP and Pillow is not installed.


.. py:function:: _should_resize(size: tuple, max_size: tuple) -> bool

   Check whether width or height is greater than maximum.


.. py:function:: _resize_image(image: PIL.Image.Image, max_size: tuple) -> PIL.Image.Image

   Resize image to fit inside maximum.


.. py:function:: tag_redraw()

   Redraw every region in Blender.



fabex.t3dn_bip.formats
======================

.. py:module:: fabex.t3dn_bip.formats


Attributes
----------

.. autoapisummary::

   fabex.t3dn_bip.formats._png_tests
   fabex.t3dn_bip.formats._jpg_tests
   fabex.t3dn_bip.formats.BIP_FORMATS
   fabex.t3dn_bip.formats.PIL_FORMATS
   fabex.t3dn_bip.formats.MAGIC_LENGTH


Classes
-------

.. autoapisummary::

   fabex.t3dn_bip.formats._BIPFormat
   fabex.t3dn_bip.formats._PILFormat


Functions
---------

.. autoapisummary::

   fabex.t3dn_bip.formats._run_test
   fabex.t3dn_bip.formats.test_formats
   fabex.t3dn_bip.formats.unsupported_formats


Module Contents
---------------

.. py:class:: _BIPFormat(exts: list, magic: bytes)

   BIP format info.


   .. py:attribute:: exts


   .. py:attribute:: magic


.. py:class:: _PILFormat(exts: list, magic: bytes, tests: list)

   PIL format info.


   .. py:attribute:: exts


   .. py:attribute:: magic


   .. py:attribute:: tests


   .. py:attribute:: supported
      :value: False



.. py:data:: _png_tests
   :value: [b'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABAQMAAAAl21bKAAAAA1BMVEUAAACnej3aAAAAAXRSTlMAQObYZgAAAApJREFUCN...


.. py:data:: _jpg_tests
   :value: [b'/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKD...


.. py:data:: BIP_FORMATS

.. py:data:: PIL_FORMATS

.. py:data:: MAGIC_LENGTH

.. py:function:: _run_test(test: bytes) -> bool

   Try a test image with Pillow.


.. py:function:: test_formats()

   Test which formats are supported by Pillow.


.. py:function:: unsupported_formats() -> bool

   Get the names of unsupported formats.



fabex.t3dn_bip.threads
======================

.. py:module:: fabex.t3dn_bip.threads


Attributes
----------

.. autoapisummary::

   fabex.t3dn_bip.threads._pending
   fabex.t3dn_bip.threads._queue_read
   fabex.t3dn_bip.threads._queue_emplace
   fabex.t3dn_bip.threads._thread_stop_signal


Functions
---------

.. autoapisummary::

   fabex.t3dn_bip.threads._read_thread
   fabex.t3dn_bip.threads._emplace_timer
   fabex.t3dn_bip.threads.load_async


Module Contents
---------------

.. py:data:: _pending
   :value: 0


.. py:data:: _queue_read

.. py:data:: _queue_emplace

.. py:data:: _thread_stop_signal
   :value: None


.. py:function:: _read_thread(stop_signal: threading.Event)

   Read image data in the background.


.. py:function:: _emplace_timer()

   Emplaces pixels into the preview object. Runs on the main thread.


.. py:function:: load_async(collection: bpy.utils.previews.ImagePreviewCollection, name: str, filepath: str, max_size: tuple, abort_signal: threading.Event)

   Load image asynchronously. Needs to be called on the main thread.



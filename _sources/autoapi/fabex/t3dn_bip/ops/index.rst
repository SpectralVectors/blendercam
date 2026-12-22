fabex.t3dn_bip.ops
==================

.. py:module:: fabex.t3dn_bip.ops


Classes
-------

.. autoapisummary::

   fabex.t3dn_bip.ops.InstallPillow


Module Contents
---------------

.. py:class:: InstallPillow

   Base class for an operator that installs Pillow.

   Usage:
   -   Inherit bpy.types.Operator and InstallPillow.
   -   Make sure to set bl_idname, it must be unique.


   .. py:attribute:: bl_label
      :value: 'Install Pillow'



   .. py:attribute:: bl_description
      :value: ''



   .. py:attribute:: bl_options


   .. py:method:: execute(context: bpy.types.Context) -> set



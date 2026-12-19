.. mod-type:: append

.. module:: bpy.types

.. class:: AddonPreferences

   .. attribute:: layout

      :type: :class:`bpy.types.UILayout` (never None)

.. class:: Menu

   .. classmethod:: append(draw_func)

   .. classmethod:: prepend(draw_func)

   .. classmethod:: remove(draw_func)

.. class:: Panel

   .. attribute:: is_registered

      :type: bool

   .. classmethod:: append(draw_func)

   .. classmethod:: prepend(draw_func)

   .. classmethod:: remove(draw_func)

.. class:: Header

   .. classmethod:: append(draw_func)

   .. classmethod:: prepend(draw_func)

   .. classmethod:: remove(draw_func)

.. class:: Operator

   .. attribute:: is_registered

      :type: bool


.. class:: OperatorProperties

   .. method:: __getattr__(key)

      :type key: str
      :mod-option arg key: skip-refine
      :rtype: typing.Any
      :mod-option rtype: skip-refine

   .. method:: __setattr__(key, value)

      :type key: str
      :mod-option arg key: skip-refine
      :type value: typing.Any
      :mod-option arg value: skip-refine
      :rtype: None
      :mod-option rtype: skip-refine

.. class:: bpy_prop_collection

   :generic-types: _GenericType1

   .. method:: __getitem__(key)

      :type key: int | str | tuple[str, ...]
      :mod-option arg key: skip-refine
      :rtype: _GenericType1
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __getitem__(key)

      :type key: slice
      :mod-option arg key: skip-refine
      :rtype: list[_GenericType1]
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: int
      :mod-option arg key: skip-refine
      :type value: _GenericType1 | None
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: str
      :mod-option arg key: skip-refine
      :type value: _GenericType1
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __iter__()

      :rtype: collections.abc.Iterator[_GenericType1]
      :mod-option rtype: skip-refine

   .. method:: __next__()

      :rtype: _GenericType1
      :mod-option rtype: skip-refine

   .. method:: __len__()

      :rtype: int
      :mod-option rtype: skip-refine

   .. method:: __contains__(key)

      :type key: str | tuple[str, str | None] | _GenericType1
      :mod-option arg key: skip-refine
      :rtype: bool
      :mod-option rtype: skip-refine

   .. method:: get()

      :rtype: _GenericType1 | _GenericType2
      :mod-option rtype: skip-refine
      :generic-types: _GenericType2

.. class:: bpy_prop_collection_idprop

   :generic-types: _GenericType1

   .. method:: __getitem__(key)

      :type key: int | str
      :mod-option arg key: skip-refine
      :rtype: _GenericType1
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __getitem__(key)

      :type key: slice
      :mod-option arg key: skip-refine
      :rtype: list[_GenericType1]
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: int | str
      :mod-option arg key: skip-refine
      :type value: _GenericType1 | None
      :mod-option arg value: skip-refine

   .. method:: __setitem__(key, value)

      :type key: int
      :mod-option arg key: skip-refine
      :type value: _GenericType1 | None
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: str
      :mod-option arg key: skip-refine
      :type value: _GenericType1
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __iter__()

      :rtype: collections.abc.Iterator[_GenericType1]
      :mod-option rtype: skip-refine

   .. method:: __next__()

      :rtype: _GenericType1
      :mod-option rtype: skip-refine

   .. method:: __len__()

      :rtype: int
      :mod-option rtype: skip-refine

   .. method:: __contains__(key)

      :type key: str | tuple[str, ...] | _GenericType1
      :mod-option arg key: skip-refine
      :rtype: bool
      :mod-option rtype: skip-refine

   .. method:: get(key, default=None)

      :type key: str
      :option key: never none
      :mod-option arg key: skip-refine
      :type default: _GenericType2
      :mod-option arg default: skip-refine
      :rtype: _GenericType1 | _GenericType2
      :mod-option rtype: skip-refine
      :generic-types: _GenericType2

   .. method:: values()

      :rtype: list[_GenericType1]
      :mod-option rtype: skip-refine

   .. method:: items()

      :rtype: list[tuple[str, _GenericType1]]
      :mod-option rtype: skip-refine

.. class:: bpy_prop_array

   :generic-types: _GenericType1

   .. method:: __get__(instance, owner)

      :rtype: :class:`bpy_prop_array`\ [_GenericType1]
      :mod-option rtype: skip-refine

   .. method:: __set__(instance, value)

      :type value: collections.abc.Iterable[_GenericType1]
      :mod-option arg value: skip-refine

   .. method:: __getitem__(key)

      :type key: int
      :mod-option arg key: skip-refine
      :rtype: _GenericType1
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __getitem__(key)

      :type key: slice
      :mod-option arg key: skip-refine
      :rtype: tuple[_GenericType1, ...]
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: int
      :mod-option arg key: skip-refine
      :type value: _GenericType1
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __setitem__(key, value)

      :type key: slice
      :mod-option arg key: skip-refine
      :type value: collections.abc.Iterable[_GenericType1]
      :mod-option arg value: skip-refine
      :option function: overload

   .. method:: __delitem__(key)

      :type key: int
      :mod-option arg key: skip-refine

   .. method:: __iter__()

      :rtype: collections.abc.Iterator[_GenericType1]
      :mod-option rtype: skip-refine

   .. method:: __next__()

      :rtype: _GenericType1
      :mod-option rtype: skip-refine

   .. method:: __len__()

      :rtype: int
      :mod-option rtype: skip-refine

.. class:: bpy_struct

   :generic-types: _GenericType1

   .. attribute:: bl_rna

      :type: :class:`bpy.types.BlenderRNA`, (never none)

   .. method:: __getitem__(key)

      :type key: int | str
      :mod-option arg key: skip-refine
      :rtype: _GenericType1
      :mod-option rtype: skip-refine

   .. method:: __setitem__(key, value)

      :type key: int | str
      :mod-option arg key: skip-refine
      :type value: _GenericType1
      :mod-option arg value: skip-refine

   .. method:: __delitem__(key)

      :type key: int | str
      :mod-option arg key: skip-refine

.. class:: BlenderRNA

   .. attribute:: properties

      :type: :class:`bpy_prop_collection` of :class:`Property`

.. class:: IDMaterials

   .. method:: __getitem__(key)

      :type key: int | str
      :mod-option arg key: skip-refine
      :rtype: :class:`Material` | None
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __getitem__(key)

      :type key: slice
      :mod-option arg key: skip-refine
      :rtype: list[:class:`Material` | None]
      :mod-option rtype: skip-refine
      :option function: overload

   .. method:: __iter__()

      :rtype: collections.abc.Iterator[:class:`Material` | None]
      :mod-option rtype: skip-refine
      :option function: overload

.. class:: ContextTempOverride

   .. method:: __enter__()

      :rtype: typing_extensions.Self
      :mod-option rtype: skip-refine

   .. method:: __exit__(exc_type, exc_val, exc_tb)

      :type exc_type: type[BaseException] | None
      :mod-option arg exc_type: skip-refine
      :type exc_val: BaseException | None
      :mod-option arg exc_val: skip-refine

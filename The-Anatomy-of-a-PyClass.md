# Intro

## Example Classes

```rust
#[pyclass(frozen, subclass)]
struct G {
    field0: i32,
    field1: i32,
}

#[pyclass(subclass, extends = G)]
struct P {
    field2: i32,
    field3: i32,
}

#[pyclass(unsendable, extends = P)]
struct G {
    field4: i32,
    field5: i32,
}
```

# Object Types

A value `G`, `P`, or `C` is identical to the raw Rust struct with no `#[pyclass]` attribute:

<img src="https://github.com/user-attachments/assets/b6570ead-a0e0-4e41-9ac2-d2bd3fed9a39" alt-text="Structs" width=70%>

A reference `&G`, `&P`, or `&C` is a glorified pointer to the corresponding value as illustrated above. Like any Rust reference, there are several locations where the pointed-to value could be, and we'll come back to that.

A `pyo3` smart-pointer such as `Py<G>` is fundamentally different than `G`, `&G`, `*const G`, or any other pure-Rust type. This pointer does not even point to a value of `G` at all; instead it points to a more complex structure that is allocated on the Python heap, with a layout that conforms to CPython's object model. This layout is implemented in `pyo3` by the `PyClassObject<G>` struct (the specifics of which are an implementation detail), which can be visualized as the following (simplified) diagram:

<img src="https://github.com/user-attachments/assets/6e2aa89b-8c92-4f41-b0aa-408cd77a2892" width=60%>


# PyClass Layout

## No Inheritance

|   |   |   |
|:--:|:--:|:--:|
| ![][G_BaseLayout] | ![][P_BaseLayout] | ![][C_BaseLayout] |

## With Inheritance

|   |   |   |
|:--:|:--:|:--:|
| ![][G_Layout] | ![][P_Layout] | ![][C_Layout] |

# Upcasting

 Py\<P\>              | Py\<G\>               | Py\<PyAny\>
:--------------------:|:---------------------:|:--------------------------:
![][UpcastPyPWithPtr] | ![][UpcastPyGWithPtr] | ![][UpcastPyObjectWithPtr]

 Py\<C\>       |  Py\<P\>       | Py\<G\>        | Py\<PyAny\>
:-------------:|:--------------:|:--------------:|:-------------------:
![][UpcastPyC] | ![][UpcastPyP] | ![][UpcastPyG] | ![][UpcastPyObject]

# Borrowing

|   |   |
|:--:|:--:|
| ![][PyRefMut_P] | ![][PyRefMut_C] |

|   |   |
|:--:|:--:|
| ![][PyRefMut_P2] | ![][PyRefMut_C2] |

## Simplifications
- Ignores padding/alignment
- Type sizes not to scale
- ZST's not shown
- Excludes pyo3 options `weakref` and `dict`
- Hide wrappers like `ManuallyDrop` and `UnsafeCell`
- Only CPython is considered


# Refs

[Structs]: https://github.com/user-attachments/assets/b6570ead-a0e0-4e41-9ac2-d2bd3fed9a39


[O_Layout]: https://github.com/user-attachments/assets/98f0db24-4777-4aba-84c8-3ba1ac32cedb
[G_Layout0]: https://github.com/user-attachments/assets/6d1c10f7-147e-486a-9aae-45f00c937d3e
[P_Layout0]: https://github.com/user-attachments/assets/b956c793-74f7-4008-a11c-5cb1ab9b54e9
[C_Layout]: https://github.com/user-attachments/assets/6d400ee7-256a-4279-9076-51471a2f9c8d

[G_Layout]: https://github.com/user-attachments/assets/570b9bbc-372b-40d5-a773-5a4c195194bf
[P_Layout]: https://github.com/user-attachments/assets/eee67851-1414-4a2f-9bcb-bbb21ff02a46

[G_BaseLayout]: https://github.com/user-attachments/assets/23ad007b-1ade-488c-9ac0-ae58c2850163
[P_BaseLayout]: https://github.com/user-attachments/assets/d3616295-79f1-4b56-a044-3405ad6e82c2
[C_BaseLayout]: https://github.com/user-attachments/assets/dabb1964-a62a-4ee5-b742-b561b08c3822

[UpcastPyPWithPtr]: https://github.com/user-attachments/assets/0364df5e-bfff-4ed3-b457-537e1e9cb4a6
[UpcastPyGWithPtr]: https://github.com/user-attachments/assets/84721cc6-d4ad-4e18-821d-335156ff5f5f
[UpcastPyObjectWithPtr]: https://github.com/user-attachments/assets/a0da2b0a-9eb7-4fcb-ada7-ca29ff061cad

[UpcastPyC]: https://github.com/user-attachments/assets/6b068543-b814-4fef-bd2c-aa70179094e2
[UpcastPyP]: https://github.com/user-attachments/assets/66a85057-be6e-4802-9fe9-ba95494b1444
[UpcastPyG]: https://github.com/user-attachments/assets/bb2ffba5-51c9-4233-bf68-de6144931c49
[UpcastPyObject]: https://github.com/user-attachments/assets/34eb9ee4-04d4-4837-82ba-f9e58914b3c8

[PyRefMut_P]: https://github.com/user-attachments/assets/2864adea-5360-4f9b-a444-eba200c57ec4
[PyRefMut_C]: https://github.com/user-attachments/assets/81bbd0c2-f178-4601-888d-57a48fb01f44

[PyRefMut_P1]: https://github.com/user-attachments/assets/22cb2dda-380e-4855-923a-adfade3f9fa2
[PyRefMut_C1]: https://github.com/user-attachments/assets/555088ea-fd9f-4edc-ae66-18bba88e1acd

[PyRefMut_P2]: https://github.com/user-attachments/assets/0c73a4da-d48e-4515-abd4-d4a7b6c190fa
[PyRefMut_C2]: https://github.com/user-attachments/assets/23af5684-8db2-4634-a014-065c7d139081

[PyRefMut_P0]: https://github.com/user-attachments/assets/d4d77ed7-b5b8-4acc-89a2-c4cb74299fa0


# Old Refs
[Structs_3D]: https://github.com/user-attachments/assets/a95cffe5-468b-4e83-91fb-661de382fbe6

[NakedLayouts_3D]: https://github.com/user-attachments/assets/eed87f31-6c6a-43eb-bce0-509b3ca783af
[Layouts_3D]: https://github.com/user-attachments/assets/17145db0-567b-4191-84fa-e77803e46ad3

[UpcastPyC_3D]: https://github.com/user-attachments/assets/ba395954-f31d-4c78-a816-c590ebd9db5f
[UpcastPyP_3D]: https://github.com/user-attachments/assets/948a4d72-1051-41bb-abb1-71b95a95d1a5
[UpcastPyG_3D]: https://github.com/user-attachments/assets/f91ed717-6f93-47c0-bde9-774203cb405a
[UpcastPyO_3D]: https://github.com/user-attachments/assets/acea1f00-cb1b-452e-8aec-e66e7b4d9188
[UpcastCombined_3D]: https://github.com/user-attachments/assets/acea1f00-cb1b-452e-8aec-e66e7b4d9188

[PyRefsP_3D]: https://github.com/user-attachments/assets/a2a55423-2dcb-47a7-b9af-6516a7f54b22

[StackAndHeap]: https://github.com/user-attachments/assets/c05b912f-40af-479e-8dad-a17fa646e874




Models are stored in `BIN/P_*.BIN` files divided into 4 sections.

## Header
The header consists in *n* number of model definitions until a **16 bytes** chunk of **0**s is reached. Each definition is structured like so:

|   Type | Name                 | Description                                        |
| -----: | -------------------- | -------------------------------------------------- |
| uint32 | Vertices data offset | Offset to the vertices (see [Vertices](#vertices)) |
| uint32 | Indices data offset  | Offset to the indices (see [Faces](#faces))        |
| uint32 | Material data offset | Offset to the faces materials                      |
| uint16 | Number of vertices   | The number of vertices for this model              |
|  uint8 | Number of faces      | The number of faces for this model                 |
|  uint8 | Unknown              | -                                                  |

## Vertices
Vertices are directly stored as a list of **3 &times; 32bits** float coordinates (XYZ).
|    Type | Name |
| ------: | ---- |
| float32 | x    |
| float32 | y    |
| float32 | z    |

## Faces
Since each face is rendered as a **QUAD**, 4 indices are needed for each face.

Each face is represented like so:
|    Type | Name     | Description              |
| ------: | -------- | ------------------------ |
|  uint16 | Index 1  | First index of the face  |
|  uint16 | Index 2  | Second index of the face |
|  uint16 | Index 3  | Third index of the face  |
|  uint16 | Index 4  | Fourth index of the face |
| float32 | Normal x | Normal x component       |
| float32 | Normal y | Normal y component       |
| float32 | Normal z | Normal z component       |


## Faces materials
For each face there exist one **10 bytes** material row:
|   Type | Name                | Description                                                                          |
| -----: | ------------------- | ------------------------------------------------------------------------------------ |
|  uint8 | Material flags      | Bitfield defining specific material flags (see [Material flags](#material-flags))    |
|  uint8 | ?                   | TBD (TODO)                                                                           |
|  uint8 | Texture id          | Texture index within the texture pack                                                |
|  uint8 | Texture pack type   | Texture pack type                                                                    |
|  uint8 | ?                   | Maybe texture pack id is 16bits?                                                     |
|  uint8 | Rendering flags     | Bitfield defining specific rendering flags (see [Rendering Flags](#rendering-flags)) |
| uint16 | Palette id / Color* | A palette identifier **or** a RGB555 encoded color depending on Material flags       |
| uint16 | -                   | Padding                                                                              |

*It is a palette id if the [material flags](#material-flags) has the **texture** bit set to 1, otherwise if it is the **color** bit, it is an RGB555 color.

### Material flags
Bitfield defining how materials should be applied
| Bit (LE) | Name       | Description                                      |
| -------: | ---------- | ------------------------------------------------ |
|        1 | ?          |                                                  |
|        2 | Texture    | Uses texture                                     |
|        3 | Color      | Uses flat color                                  |
|        4 | ?          |                                                  |
|        5 | Inversed X | If set, will be rendered with X inversed texture |
|        6 | Inversed Y | If set, will be rendered with Y inversed texture |
|        7 | ?          |                                                  |
|        8 | ?          |                                                  |

### Rendering flags
Bitfield defining how materials should be rendered
| Bit (LE) | Name        | Description              |
| -------: | ----------- | ------------------------ |
|        1 | Transparent | Render with transparency |
|        2 | ?           |                          |
|        3 | ?           |                          |
|        4 | ?           |                          |
|        5 | ?           |                          |
|        6 | ?           |                          |
|        7 | ?           |                          |
|        8 | ?           |                          |

## Accessing textures

In the **model packs** definitions, textures are referenced using a `type` and an `id`. The `type` seems to be depending on the model file referring to it.

Let's take an example within the `P_SEL.BIN`, it contains models of the stage selection screen:
![image](https://github.com/jevarg/re-virtua-cop-2/assets/2744572/e26eed95-9f77-44e7-b59c-3ab9c6bdb880)

Each stage "card" here is an actual 3D model with textures mapped onto it. ([see in the explorer](https://jevarg.github.io/re-virtua-cop-2/#/Model/P_SEL.BIN)).

We will concentrate on the Beginner stage card here. It is the first model defined in the file at `0x00`. The texture with the car image is referenced by the material **#3**.

To find that, we go first to the model definition at `0x00` in order to get the materials offset in the file:

![image](https://github.com/jevarg/re-virtua-cop-2/assets/2744572/295058f3-69dd-48b0-87bd-3677593004d2)

Now that we know the material offset (`0x00000448`), we can read the material **#3** (highlighted here):
![image](https://github.com/jevarg/re-virtua-cop-2/assets/2744572/6967c954-3c95-458e-a67a-4371b8280be5)

As we know from the [face materials data structure](#faces-materials), we can read these values:
| Name          | Value  |
| ------------- | ------ |
| TextureID     | `0x6A` |
| TexturePackID | `0x06` |


`TextureID` will be the one referring to the texture (ofc), BUT, it always seems to be offsetted by the `Offset` value in the [texture pack data structure](https://github.com/jevarg/re-virtua-cop-2/wiki/Textures#texture-pack) defined in the game's executable.

`TexturePackID` refers to the `Type` of the [texture pack data](https://github.com/jevarg/re-virtua-cop-2/wiki/Textures#texture-pack-type).

So, putting everything together with some pseudo code:
```c
// Current model pack file is P_SEL.BIN
uint8_t textureIdOffset = 0x40; // "Offset" field of texture pack definition
uint8_t textureId = 0x6A - textureIdOffset; // Subtracting the offset, resulting in 0x2A
uint8_t texturePackId = 0x06; // As seen in Textures#texture-pack-type, it means T_SELECT.BIN
```

We finally get the texture with id `0x2A`:

![image](https://github.com/jevarg/re-virtua-cop-2/assets/2744572/50f8ab7a-97a4-42fd-81e6-abc1d4810007)


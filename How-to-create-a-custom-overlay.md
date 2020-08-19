Overlays are split into both resource packs and datapacks. This is because each overlay
requires an item, so additional overlays must be defined on the server (resource packs
are client-side only). The datapack defines what item enables an overlay, and the resource
pack defines what an overlay looks like.

The location of the JSON files in a datapack and resource pack determine which ones represent the same overlay.

- Datapack overlays follow this path:
  - `data/<namespace>/framity/overlays/<overlay_name>.json`
- Resource pack overlays follow this path:
  - `assets/<namespace>/framity/overlays/<overlay_name>.json`

Replace `<namespace>` and `<overlay_name>` with the namespace and overlay name you want to use.

For example, the file `data/customoverlay/framity/overlays/diamond.json` inside a datapack
and the file `assets/customoverlay/framity/overlays/diamond.json` inside a resource pack
both represent parts of the overlay `customoverlay:diamond`.

# Datapack

The overlay datapack format is very simple; it is an object with a single field: `"trigger"`.
`"trigger"` is an ingredient, the same ingredient that vanilla recipes use.

## Ingredient

An ingredient is an object that can have either an `"item"` or a `"tag"` field.
An `"item"` is a string containing the namespaced ID of the item that's used to show the overlay.
A `"tag"` is a string containing the namespaced tag that's items are used to show the overlay.

## Example

```json
{
  "trigger": {
    "item": "minecraft:wheat_seeds"
  }
}
```

# Resource Pack

The overlay resource pack format is more complicated. It is an object whose keys and values are as follows:

Key | Value Type | Value Meaning
-|-|-
`"parent"` | String | Namespaced ID of the overlay to use as a parent (see [Parenting](#parenting)).
`"offsets"` | Sided map | See [Offsets Definition](#offsets-definition) and [Sided Map](#sided-map).
`"textureSource"` | Texture source | See [Texture Source Definition](#texture-source-definition).
`"coloredLike"` | String | Namespaced ID of the block to use colors from. Usually used for biome colors.

## Custom Textures

Overlays can use custom textures, but by default, no textures in a resource pack will be loaded unless
a block or item uses them. Framity provides a way around this: by placing textures in the folder
`assets/<namespace>/textures/framity`, Framity will force Minecraft to load it
(replace `<namespace>` with the namespace you want to use for your textures).

### Custom Texture Example

`assets/custom_texture/textures/framity/my_custom_texture.png` would be accessible in an overlay via `custom_texture:my_custom_texture`

## Parenting

Overlay definitions in resource packs can use parents. With no parent, the only field that is required is `"textureSource"`.
Any missing fields will simply be ignored.
If a parent is defined, then any missing fields will check the parent, and if present, the parent values for each field will be used.

## Sided Map

A sided map is a list of objects that have the field `"sides"`, which
is a list of the sides of the frame that the other fields apply to.
The values in `"sides"` should be one or more of the following:
- `"north"`
- `"south"`
- `"east"`
- `"west"`
- `"up"`
- `"down"`

## Offsets Definition

An offsets is a [Sided Map](#sided-map) containing `"uOffsetter"`, `"vOffsetter"`, or both, containing [Offsetter](#offsetter)(s).

### Offsetter

An offsetter is either a [Zero](#zero) or a [Remap](#remap)

#### Zero

A zero is an object containing the field `"zero"`. Its value does not matter; the field is only a marker.

#### Remap

A remap is an object containing the field `"remap"`. `"remap"` is a dictionary that maps UVs.
Any UV key will be replaced with the associated value when the texture is applied.

## Texture Source Definition

A texture source object is either a [Single](#single) or a [Sided](#sided).

### Single

A single is an object containing the field `"single"`. `"single"` is a namespaced ID for the texture to use for all sides of the frame.

### Sided

A sided is an object containing the field `"sided"`. `"sided"` is a [Sided Map](#sided-map) of [Sided Texture](#sided-texture)

#### Sided Texture

A sided texture is an object containing the field `"texture"`. `"texture"` is a namespaced
ID for the texture to use for the sides of the frame defined by `"sides"`.

## Examples

`assets/framity/framity/overlays/grass_shaped.json`:
```json
{
  "offsets": [
    {
      "sides": [ "north", "south", "east", "west" ],
      "vOffsetter": {
        "zero": {}
      }
    }
  ]
}
```

`assets/framity/framity/overlays/grass.json`:
```json
{
  "parent": "framity:framity/overlays/grass_shaped.json",
  "textureSource": {
    "sided": [
      {
        "sides": [ "up" ],
        "texture": "minecraft:block/grass_block_top"
      },
      {
        "sides": [ "north", "south", "east", "west" ],
        "texture": "minecraft:block/grass_block_side_overlay"
      }
    ]
  },
  "coloredLike": "minecraft:grass_block"
}
```
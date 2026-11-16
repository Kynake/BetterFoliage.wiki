This is the list of features and their configs for Better Foliage Legacy Edition versions 2.0.0 or later.
For versions 1.2.4 or earlier check the [Features (1.2.4)](https://github.com/Kynake/BetterFoliage/wiki/Features-(1.2.4)) page.

***
For information about mod-specific configs check the [Mod Compatibility Configs](https://github.com/Kynake/BetterFoliage/wiki/Mod-Compatibility-Configs) wiki page.<br>
For information about Block Filters check [this](https://github.com/Kynake/BetterFoliage/wiki/Block-Filters) wiki page.<br>
For information about Biome Filters check [this](https://github.com/Kynake/BetterFoliage/wiki/Biome-Filters) wiki page.

Many of these features can also have additional custom textures added by resource packs. For more information check [this](https://github.com/Kynake/BetterFoliage/wiki/Resource-Pack-Integration) wiki page.
***

## Algae

Comparison:
<img width="960" height="526" alt="algae_on" src="https://github.com/user-attachments/assets/8d772d68-b5a2-42c3-9766-cca58e18e4bc" />
<img width="960" height="526" alt="algae_off" src="https://github.com/user-attachments/assets/d0c208dd-5263-4851-9411-95786a810f1e" />

Configurations:

- **Enabled:** Toggle algae on or off _(default: true)_.
- **Horizontal Offset:** Horizontal distance to randomly shift algae sideways by _(default: 0.1)_.
- **Size:** Scale of the algae texture _(default: 1)_.
- **Threshold:** Chance for each dirt block to have an algae on top _(default: 0.5)_.
- **Mix Textures:** Allow mixing two different textures for each rendered algae _(default: true)_.
- **Biome Filters:** A list of biomes filters that determine where algae are can appear. Check the [Biome Filters](https://github.com/Kynake/BetterFoliage/wiki/Biome-Filters) wiki page for more info _(default: empty)_.

***
## Better Cactus

Comparison:
<img width="960" height="526" alt="better_cactus_on" src="https://github.com/user-attachments/assets/bcd7141e-df05-48ab-be28-2a481ec48dda" />
<img width="960" height="526" alt="better_cactus_off" src="https://github.com/user-attachments/assets/550e190f-e3d6-44ad-80bd-6a16d30594b4" />

Configurations:

- **Stem:** Render extra textures in the main body of cactus blocks _(default: true)_.
- **Arms:** Render occasional arms in the sides of cactus blocks _(default: true)_.
- **Arm Offset:** Offset of the cactus arms along the horizontal and vertical axes of each side _(default: 0.1)_.
- **Arm Size:** Size of the cactus arms _(default: 0.8)_.
- **Arm Chance:** Chance that each side of a cactus block will have an arm _(default: 0.25)_.
- **Stem Size variation:** Amount of random variation on cactus stem sizes _(default: 0.1)_.

***
## Better Lilypads

Comparison:
<img width="960" height="526" alt="better_lilypads_on" src="https://github.com/user-attachments/assets/46bcb8e7-0d95-4370-818f-050721f3fc84" />
<img width="960" height="526" alt="better_lilypads_off" src="https://github.com/user-attachments/assets/8e165bbe-6de9-42c1-9ba8-74cd567bcbd8" />

Configurations:

- **Enabled:** Toggle Better Lilypads on or off _(default: true)_.
- **Horizontal Offset:** The distance lilypad flowers are shifted horizontally, in blocks _(default: 0.1)_.
- **Flower Chance:** Chance of a lilypad having a flower on top _(default: 0.25)_.
- **Flower Size:** Size of the lilypad flowers _(default: 0.5)_.

***
## Connected Grass

Comparison:
<img width="960" height="526" alt="connected_grass_on" src="https://github.com/user-attachments/assets/ce553f79-0829-4434-9ab8-9b67fd5c36e2" />
<img width="960" height="526" alt="connected_grass_off" src="https://github.com/user-attachments/assets/6bb64d79-ec2f-458a-80c0-ea16a987afca" />

Connected snow can also be enabled in the Connected Grass options menu:
<img width="960" height="526" alt="connected_snow_on" src="https://github.com/user-attachments/assets/7e616c13-8d30-4c65-9df2-899865dafd93" />
<img width="960" height="526" alt="connected_snow_off" src="https://github.com/user-attachments/assets/facf4695-f87a-4875-8827-3f175dc1c3db" />

Configurations:
- **Enabled:** Toggle Connected Grass on or off _(default: true)_.
- **Connected Snow:** Toggle Connected Snow on or off _(default: false)_.

***
## Coral

Comparison:
<img width="960" height="526" alt="coral_on" src="https://github.com/user-attachments/assets/814103a1-2427-4290-ba33-9402c5bc1546" />
<img width="960" height="526" alt="coral_off" src="https://github.com/user-attachments/assets/92a7dfad-7980-4e79-abf2-e532bb0dc075" />

Configurations:

- **Render Coral Branches:** Should render coral branches on underwater sand blocks? _(default: true)_.
- **Render Coral Crust:** Should render flat coral overlays on underwater sand blocks? _(default: true)_.
- **Shallow Water Coral:** Allow coral to appear on 1 block deep water _(default: false)_.
- **Horizontal Offset:** The distance coral is shifted horizontally, in blocks _(default: 0.2)_.
- **Vertical Offset:** The distance coral is shifted vertically, in blocks _(default: 0.1)_.
- **Coral Size:** Size of the coral branches that stick out _(default: 0.7)_.
- **Crust size:** Size of the flat coral that covers the sand block _(default: 1.4)_.
- **Coral chance:** Chance that each face of a block will render coral _(default: 0.5)_.
- **Threshold:** Chance that a valid sand block will have this feature. Used as a cutoff value in a 3D noise generator _(default: 0.75)_.
- **Mix Coral:** Allow mixing of two different textures for each rendered coral branch _(default: true)_.
- **Mix Crust:** Allow use of different coral crust textures for each side of the host block _(default: true)_.
- **Biome List:** A list of biomes filters that determine where coral can appear. Check the [Biome Filters](https://github.com/Kynake/BetterFoliage/wiki/Biome-Filters) wiki page for more info _(default: empty)_.

***
## Extra Leaves

Comparison:
<img width="960" height="526" alt="extra_leaves_on" src="https://github.com/user-attachments/assets/afbe7d10-1264-4f15-8954-7f430a49c3ec" />
<img width="960" height="526" alt="extra_leaves_off" src="https://github.com/user-attachments/assets/99f2a460-e638-408e-8174-13794844f4cd" />

You can enable Dense Mode for even rounder leaves
<img width="960" height="526" alt="dense_mode" src="https://github.com/user-attachments/assets/cbfa40c7-5949-4b96-9099-74be118b0a0e" />

If dense Mode is enabled, the rendering of the base leaf block can then also be disabled:
<img width="960" height="526" alt="no_base_render" src="https://github.com/user-attachments/assets/59583cf5-d4aa-4e3f-bccb-84f3fda56313" />

Snow coverings appear when a snow layer block is above a leaf blocks:
<img width="960" height="526" alt="snow_cover_on" src="https://github.com/user-attachments/assets/21e80a01-8130-47ea-a5e3-1a051928102c" />
<img width="960" height="526" alt="snow_cover_off" src="https://github.com/user-attachments/assets/6a221d16-6ab1-4e98-a22b-38d98b37bda6" />

Configurations:

- **Enabled:** Toggle Extra Leaves on or off _(default: true)_.
- **Enable Snow:** Render an extra snow overlay on top of a leaf block if it is covered by a layer of snow _(default: true)_.
- **Surface Only:** Extra Leaves will only be rendered on blocks with at least one exposed side. A side is marked as exposed if it's neighbor is not a full opaque block nor another leaf block _(default: true)_.
- **Horizontal Offset:** The distance extra leaves are shifted horizontally, in blocks _(default: 0.2)_.
- **Vertical Offset:** The distance extra leaves are shifted vertically, in blocks _(default: 0.1)_.
- **Size:** Size of the extra leaf textures _(default: 1.4)_.
- **Dense Mode:** Render a cross square of extra leaves on all three axes of a leaf block, not just the vertical axis _(default: false)_.
- **Render Base Block:** Should the base leaf block be rendered alongside the extra leaves? Only works with Dense Mode _(default: true)_.


The textures used for the Extra Leaves are created dynamically from the base leaf texture and a cutout mask.<br>
You can also create your own custom leaf cutout textures for modded leaves. For more information check the [Resource Pack Integration](https://github.com/Kynake/BetterFoliage/wiki/Resource-Pack-Integration) wiki page.

***
## Falling Leaves
<img width="960" height="526" alt="falling_leaves_default" src="https://github.com/user-attachments/assets/a3ad9ac3-38bf-4d05-878a-eff8350dc88b" />

Coniferous trees, like spruce, have a different particle texture:
<img width="960" height="526" alt="falling_leaves_spruce" src="https://github.com/user-attachments/assets/583d8521-6047-406f-85c6-43d6feada408" />

Jungle trees also have a slightly different particle texture:
<img width="960" height="526" alt="falling_leaves_jungle" src="https://github.com/user-attachments/assets/f5fec08c-c6d3-423f-92ea-62884f1edc15" />

Configurations:

- **Enabled:** Toggle Falling leaves on or off _(default: true)_.
- **Particle Speed:** Speed of the particle when falling _(default: 0.05)_.
- **Rotation Speed:** Leaf particle rotation speed _(default: 1)_.
- **Ground Dampening:** Dampening value of the settling effect to apply to the leaf when hitting the ground. The smaller this value, the quicker the particle stops moving once it hits the ground _(default: 0.7)_.
- **Wind Strength:** Magnitude of wind effects in good weather. Spread of normal distribution centered on 0 _(default: 0.5)_.
- **Storm Strength:** Additional magnitude of wind effects in rainy weather. Spread of normal distribution centered on 0 _(default: 0.8)_.
- **Size:** Size of the falling leaf particles _(default: 0.075)_.
- **Particle Chance:** Chance that a random tick on a leaf block will spawn a leaf particle _(default: 0.05)_.
- **Perturbation:** Magnitude of perturbation effect. Adds a corkscrew-like motion to the particle synchronized to its rotation _(default: 0.25)_.
- **Maximum Particle Lifetime:** Maximum lifetime of particle, in seconds. Minimum lifetime is 60% of this value _(default: 5)_.
- **Particle Fadeout Time:** How long the leaf fadeout should last, in seconds _(default: 1)_.
- **Fadeout on ground hit:** Should the leaf immediately start to fade out when hitting the ground? _(default: false)_.
- **Opaque particles:** Stop transparent blocks obscuring particles even when particle is in front _(default: true)_.

You can also add your own custom leaf particles for other modded trees. For more information check the [Resource Pack Integration](https://github.com/Kynake/BetterFoliage/wiki/Resource-Pack-Integration) wiki page.

***
## Netherrack Vines

Comparison:
<img width="960" height="526" alt="netherrack_vines_on" src="https://github.com/user-attachments/assets/c44301fa-3e98-49bb-a5e9-fc337e8595bf" />
<img width="960" height="526" alt="netherrack_vines_off" src="https://github.com/user-attachments/assets/1df729d7-3e4b-4588-bc2d-6444e2ca402d" />

Configurations:

- **Enabled:** Toggle Netherrack Vines on or off _(default: true)_.
- **Horizontal Offset:** The distance the vines are shifted horizontally, in blocks _(default: 0.2)_.
- **Minimum Height:** Minimum random height of a netherrack vine _(default: 0.6)_.
- **Maximum Height:** Maximum random height of a netherrack vine _(default: 0.8)_.
- **Size:** Size of the netherrack vine texture _(default: 1)_.
- **Mix Textures:** Allow mixing two different textures for each rendered vine _(default: true)_.

***
## Reeds

Comparison:
<img width="960" height="526" alt="reeds_on" src="https://github.com/user-attachments/assets/4e2926de-a077-4500-a673-dc3a75bb958a" />
<img width="960" height="526" alt="reeds_off" src="https://github.com/user-attachments/assets/4c298bcb-7a79-4810-9712-0de46fa80e18" />

Configurations:

- **Enabled:** Toggle Reeds on or off _(default: true)_.
- **Horizontal Offset:** The distance reeds are shifted horizontally, in blocks _(default: 0.2)_.
- **Minimum Height:** Minimum random height of a reed _(default: 1.7)_.
- **Maximum Height:** Maximum random height of a reed _(default: 2.2)_.
- **Size:** Size of the reed texture_(default: 1)_.
- **Threshold:** Chance that a valid dirt block will have this feature. Used as a cutoff value in a 3D noise generator _(default: 0.5)_.
- **Mix Textures:** Allow mixing two different textures for each rendered reed _(default: true)_.
- **Biome Filters:** A list of biomes filters that determine where reeds can appear. Check the [Biome Filters](https://github.com/Kynake/BetterFoliage/wiki/Biome-Filters) wiki page for more info _(default: empty)_.

***
## Rising Souls
<img width="960" height="526" alt="rising_souls" src="https://github.com/user-attachments/assets/f50237e7-8d18-48c1-9c56-4a2b13c2ad5b" />

Configurations:

- **Enabled:** Toggle Rising Souls on or off _(default: true)_.
- **Particle Speed:** Ascent speed of a soul particle _(default: 0.1)_.
- **Particle Chance:** Chance that a random tick on a Soul Sand block will spawn a particle _(default: 0.02)_.
- **Perturbation:** Magnitude of perturbation effect. Adds a corkscrew-like motion to the particle _(default: 0.05)_.
- **Head Size:** Size of the soul head particle _(default: 1)_.
- **Trail Size:** Initial size of the trail particles that follow the head particle _(default: 0.75)_.
- **Trail Density:** Every Nth tick, add a particle to the trail _(default: 3)_.
- **Size Decay:** Trail particle size relative to its size in the previous tick. The smaller this number is, the quicker the trail reduces in size _(default: 0.97)_.
- **Opacity:** Opacity of the particle effect. The closer this value is to 0, the fainter the soul particles will appear _(default: 0.5)_.
- **Maximum Particle Lifetime:** Maximum lifetime of particle, in seconds. Minimum lifetime is 60% of this value _(default: 4)_.

***
## Round Logs

Comparison:
<img width="960" height="526" alt="round_logs_on" src="https://github.com/user-attachments/assets/bcd69eaa-a718-4241-b7cd-ce7e3774b6ab" />
<img width="960" height="526" alt="round_logs_off" src="https://github.com/user-attachments/assets/f8c25d56-5543-4c62-9064-851dbf27a595" />

Configurations:

- **Enabled:** Toggle Round Logs on or off _(default: false)_.
- **Small chamfer radius:** How much to chop off from the log corners _(default: 0.25)_.
- **Large chamfer radius:** How much to chop off from the log corners, when it is connected to other blocks on two of its sides. _(default: 0.5)_.
- **Connect to other solids:** Should round logs connect to other non-log solid blocks? _(default: false)_.
- **Lenient connections:** Allow logs to connect to each other when forming an L shape, not requiring a full 2x2 grid _(default: true)_.
- **Connect to perpendicular logs:** Link perpendicular logs by rendering an end cap from one round log at the same coordinates as the adjacent log _(default: true)_.
- **Connect Grass:** Render a grass block under round logs instead of dirt if there's another grass block adjacent to it _(default: true)_.
- **Z-Protection:** How much to shrink the radius of perpendicular end caps to prevent z-fighting. Higher values prevent the end caps from having visible distortion from up close, but may flicker (z-fight) when viewed from afar. This value should be kept as high as possible without noticing any visual glitches _(default: 0.99)_.

***
## Short Grass and Mycelium

Comparison:
<img width="960" height="526" alt="short_grass_on" src="https://github.com/user-attachments/assets/29857ec6-3425-4810-9ac5-df6e360bd9f7" />
<img width="960" height="526" alt="short_grass_off" src="https://github.com/user-attachments/assets/2d7cf2d1-336d-48ea-8edd-f4f97c4d8fc7" />

Short grass can also be configured to appear on snow covered grass blocks:
<img width="960" height="526" alt="short_grass_snowed" src="https://github.com/user-attachments/assets/fff2f87d-9d3b-4c0a-8d9f-a3307e1ecffa" />

Short mycelium grass works similarly:
<img width="960" height="526" alt="short_mycelium_on" src="https://github.com/user-attachments/assets/e552a75c-829b-42c1-a229-7618f305f3a8" />
<img width="960" height="526" alt="short_mycelium_off" src="https://github.com/user-attachments/assets/fb7772e4-20a7-4ad4-9d4f-049b23a89808" />

Configurations:

- **Enable Grass:** Toggle Short Grass on or off _(default: true)_.
- **Enable Mycelium:** Toggle Short Mycelium on or off _(default: true)_.
- **Enable Snow:** Render snow tinted short grass if the block is covered in snow _(default: true)_.
- **Horizontal Offset:** The distance short grass and mycelium are shifted horizontally, in blocks _(default: 0.2)_.
- **Minimum Height:** Minimum height of the short grass / mycelium _(default: 0.6)_.
- **Maximum Height:** Maximum height of the short grass / mycelium _(default: 0.8)_.
- **Size:** Size of the short grass / mycelium textures _(default: 1)_.
- **Mix Textures:** Allow mixing two different textures for each tuft of grass/mycelium in each block. Does not work if using generated textures _(default: true)_.
- **Use generated grass texture:** Dynamically generate a texture for the short grass by copying the top half of the tallgrass texture from the current resource pack _(default: false)_.

***
_Last updated: Version 2.0.0_
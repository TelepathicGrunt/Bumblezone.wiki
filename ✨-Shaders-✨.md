# WORK IN PROGRESS DOC. 
# NOT ACCURATE AT THE MOMENT UNTIL FUTURE BUMBLEZONE UPDATE

## Dimension being too dark with Shaders

Most shaders are specifically hardcoded to give the Nether ambient lighting but provide no support for modded/datapack dimension ambient lighting. As a result, the Bumblezone dimension tends to be given Overworld lighting by shaders and since Bumblezone has a ceiling, the dimension ends up super dark. And example of the dimension being super dark with Complementary Reimagined shader is shown below:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/633a9395-ca8c-48d1-9396-1e6ff11765cc" />

<br></br>

The workaround right now is to disable the shader when you are in Bumblezone dimension or find a way to edit the shader to apply ambient lighting to the Bumblezone dimension. 

Otherwise, you should report the issue to the shader dev to add detection/support for ambient lighting in Bumblezone dimension. (In fact, the dimension type file in Bumblezone already has the ambient light value specified which vanilla Minecraft reads and applies already. Shaders, Optifine, and Iris should update to read and apply this dimension data automatically in my opinion)

## Enabling Emissive (Glowing) Bumblezone Textures

Bumblezone in 1.20.1 and newer ships with an internal resourcepack called "Emissive Shaders". 

To activate said resourcepack, go into the game, go to resourcepacks menu, find the resourcepack, and move it over to the right side. Once activated, some of Bumblezone blocks and items will now be emissive when used with some shaders. Example of me moving the resourcepack to the right side column:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/04636d02-5afc-4635-9826-c67573c58369" />

<br></br>

Whether the shader or emissive texture mod will actually work with this resourcepack is up to the implementation of those shader/mods. Bumblezone follows the Optifine format using `_e` and `_s` files to mark what is emissive so any issues with shaders/mods should be reported to those other devs for not maintaining compat with the Optifine format.
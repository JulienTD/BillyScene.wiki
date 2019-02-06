# Sprites

## Sprite Struct

`typedef struct bs_sprite_s`  
`{`  
&nbsp;&nbsp;&nbsp;&nbsp;`char *id_sprite;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfSprite *sprite;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfTexture *texture;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2i size;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2f offset;`  
&nbsp;&nbsp;&nbsp;&nbsp;`short layer;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2f pos;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2f pos_s;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2f scale;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfVector2f speed;`  
&nbsp;&nbsp;&nbsp;&nbsp;`bool is_init;`  
&nbsp;&nbsp;&nbsp;&nbsp;`bool enabled;`  
&nbsp;&nbsp;&nbsp;&nbsp;`char *curr_anim;`  
&nbsp;&nbsp;&nbsp;&nbsp;`bs_list_t *anims;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfRenderStates *rs;`  
`} bs_sprite_t;`  

`id_sprite`: Is a unique identifier.  
`sprite`: SFML sprite.  
`texture`: SFML texture.  
`size`: Size of the sprite.  
`offset`: set the offset of the sprite.  
`layer`: Set the sprite layer (makes it possible to decide which component is over another component)  
`pos`: the position of the sprite.  
`pos_s`: ?.  
`scale`: the scale of the sprite.  
`speed`: movement speed of the sprite.  
`is_init`: Internal value for the sprite renderer (shouldn't be modified but the user).  
`enabled`: Boolean for if the sprite should be rendered.  
`cur_anime`: Animation name that is being played.  
`anims`: List of animation connected to the sprite.  
`rs`: var to handle shaders.  

## Sprite Functions

`bool bs_sprite_add_to_scene(bs_scene_t *scene, bs_sprite_t *sprite)`  
Adds sprite to a specified scene.  
`scene`: Scene where the sprite should be added.  
`sprite`: Sprite to add to the scene.  

`bs_sprite_t *bs_sprite_create(char *id, const char *texture_path)`  
Creates and populate the bs_sprite_s struct.  
`id`: Unique identifier for the sprite.  
`texture_path`: path to the texture.  

`bs_sprite_t *bs_sprite_get_by_id(bs_scene_t *scene, char *id)`  
Returns a sprite with specified id.  
`scene`: where the sprite should be located.  
`id`: Unique identifier of the sprite.  

`bool bs_sprite_render(bs_frame_t *frame, bs_sprite_t *sprite)`  
Renders a sprite.  
`frame`: Frame where the Sprite should be rendered.  
`sprite`: Sprite to render.  

`bool bs_sprite_set_pos(bs_sprite_t *sprite, float x, float y)`  
Sets the sprite position.  
`sprite`: Sprite that should be affected.  
`x`: new x position.  
`y`: new y position.  

`bool bs_sprite_set_offset(bs_sprite_t *sprite, float offset_x, float offset_y)`  
Sets the sprite offset.  
`sprite`: Sprite to be affected.  
`x`: new x offset.  
`y`: new y offset.  

`bool bs_sprite_set_scale(bs_sprite_t *sprite, float x, float y)`  
Sets the sprite scale.  
`sprite`: Sprite to be affected.  
`x`: new x scale.  
`y`: new y scale.  

`bool bs_sprite_set_size(bs_sprite_t *sprite, int x, int y)`  
Sets the sprite's size.  
`sprite`: Sprite to be affected.  
`x`: new width.  
`y`: new height.  

`bool bs_sprite_set_speed(bs_sprite_t *sprite, float x, float y)`  
Sets the sprite's speed.  
`sprite`: Sprite to be affected.  
`x`: new x speed.  
`y`: new y speed.  

`void bs_sprite_destroy(bs_sprite_t *sprite)`  
Destroys sprite.  
`sprite`: Sprite to be destroyed.  

`bool bs_sprite_set_layer(bs_sprite_t *sprite, short layer)`  
Set the sprite layer.  
`sprite`: Sprite to be affected.  
`layer`: layer which you want to set the sprite.  


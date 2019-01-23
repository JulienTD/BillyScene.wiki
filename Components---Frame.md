# Frame

## Frame Struct

`typedef struct bs_frame_s`  
`{`  
&nbsp;&nbsp;&nbsp;&nbsp;`int height;`  
&nbsp;&nbsp;&nbsp;&nbsp;`int width;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfEvent event;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfRenderWindow *window;`  
&nbsp;&nbsp;&nbsp;&nbsp;`sfClock *clock;`  
&nbsp;&nbsp;&nbsp;&nbsp;`char *current_scene;`  
&nbsp;&nbsp;&nbsp;&nbsp;`char *last_scene;`  
&nbsp;&nbsp;&nbsp;&nbsp;`bs_list_t *scenes;`  
&nbsp;&nbsp;&nbsp;&nbsp;`int components_volume_level;`  
&nbsp;&nbsp;&nbsp;&nbsp;`int max_tick;`  
&nbsp;&nbsp;&nbsp;&nbsp;`struct bs_sprite_s *cursor;`  
&nbsp;&nbsp;&nbsp;&nbsp;`void *data;`  
`} bs_frame_t;`  

`height`: Height of the window.  
`width`: Width of the window.  
`event`: SFML event.  
`window`: SFML Window.  
`clock`:  SFML Clock.  
`current_scene`: Scene name currently loaded.  
`last_scene`: Previous scene loaded.  
`scenes`: List of scenes attached to the Frame struct.  
`components_volume_level`: Volument level for components on Frame.  
`max_tick`:  ?.  
`cursor`:  Sprite to represent user cursor.  
`data`: Variable where you attach your information to the scene.

## Frame Functions

`bs_frame_t *bs_frame_create(void)`  
Create frame structure.  

`void bs_frame_destroy(bs_frame_t *frame)`  
Free the frame structure.  
`frame`: Frame struct to destroy.  

`bool bs_frame_set_cursor(bs_frame_t *frame, char *path)`  
Sets the new frame cursor.  
`frame`: frame struct to set cursor.  
`path`:  path of the Cursor texture.  
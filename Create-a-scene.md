A scene is defined as an object named "bs_scene_t", it will contains all components.
To create it you will have to choose an id, each id must be unique.

```
bs_scene_t *scene = bs_scene_create("my custom id");
```

Now that you have your scene, you can add components and attach events to it.<br>
To attach events: [click here](https://github.com/JulienTD/BillyScene/wiki/Attach-events-to-scenes)<br>
To add components: [click here](https://github.com/JulienTD/BillyScene/wiki/Add-components-to-scenes)<br>
<br>
The scenes also support a tick system. A tick means the number of times the scene has been rendered. It can be useful to have a link with the time elapsed.<br>
Once you have your scene ready, you will have to add it to a frame.
```
bs_scene_add_to_frame(frame, scene);
```
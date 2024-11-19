The GDExtension offers partial bindings for GDScript, based on the official [`dear_bindings`](https://github.com/dearimgui/dear_bindings). If there's an ImGui feature you want which isn't available in GDScript, please submit an issue.

Function names [may differ slightly](https://github.com/dearimgui/dear_bindings?tab=readme-ov-file#overloaded-functions) from the original C++ API. A complete list is available in the Godot editor (press F1 and search for ImGui or a method name).

Where the ImGui API uses pointers to pass a single variable by reference, the GDScript bindings use one-element arrays, similar to the `progress` parameter in [`ResourceLoader.load_threaded_get_status`](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html#class-resourceloader-method-load-threaded-get-status).

For example:
```gdscript
var mynum := [42]

func _process(_delta):
    ImGui.Begin("window name")
    ImGui.DragInt("my number", mynum)
    ImGui.Text("number = %d" % mynum[0])
    ImGui.End()

```

> [!NOTE]
> When dealing with parameters like this, it's important to use an array variable, because it's the array that will be modified. This doesn't work:
> ```gdscript
> # don't do this!
> ImGui.DragInt("an integer", [an_integer])
> ```

* [GdsDemo](https://github.com/pkdawson/imgui-godot/tree/master/doc/examples/GdsDemo)
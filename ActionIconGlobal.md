The Brains. It contains multiple static function to be accessed just like any autoload.

### Properties
| name  | description |
| ------------- | ------------- |
| const  `asset_path : StringName = &"..." `| The folder to search for the icons, if you want to change the icons you can change this.|


### Methods
_Note: all methods are `static`_

| name  | description |
| -------- | --------:|
| `get_event_name_path(event_name: String, outline: bool = false) -> String` | it returns a string with the exact path to search for the icon |
| `event_has_icon(event_name: String, outline: bool = false) -> bool` | Uses ResourceLoader to check if theres an image with the event_name _(it constructs the path automatically)_ |
| `event_get_icon(event_name: String, outline: bool = false) -> String` | With the two functions above, it return the icon path, proved to exist |
| `get_icon(action: StringName,action_index: int,outline: bool = false) -> Texture2D` | With the `action` it search for it in the `InputMap`, then it gets the events and uses `action_index` to get it, then checks if it exist and it loads the image or returns null if theres none |
| `get_icon_by_event(event: InputEvent) -> Texture2D` | The same as `get_icon` but with an event instead of a action|
| `_format_event_name(event_name: String) -> String` | I have the assets in very specific names to be loaded directly. Essentialy: 1. lower case the string, 2. removes _" (physical)"_ from the end _(if contains it)_, 3. converts it into snake_case by turning the spaces into "_" |



# terminator\_dbus

Terminator D-Bus package.

Python library to interact with Terminator through D-Bus.

Classes:

- **`LayoutTree`** –

  Inspect one window's layout without making further D-Bus calls.
- **`TerminalExtension`** –

  Call the bundled plugin and decode its layout queries into Python objects.
- **`Terminator`** –

  Provide Python methods for Terminator's complete D-Bus interface.
- **`TerminatorError`** –

  Report a terminal creation failure returned by Terminator.

Functions:

- **`get_bus_name`** –

  Return the D-Bus service and interface name for a display.
- **`get_parser`** –

  Return the CLI argument parser.
- **`install_plugin`** –

  Install the bundled plugin in Terminator's plugin directory.
- **`main`** –

  Run the main program.

Attributes:

- **`BUS_BASE`** (`Final`) –

  Base name of Terminator's D-Bus service and interface.
- **`BUS_PATH`** (`Final`) –

  Object path of Terminator's D-Bus service.
- **`EXTENSION_INTERFACE`** –

  D-Bus interface exported by the bundled Terminator plugin.
- **`EXTENSION_PATH`** –

  Object path exported by the bundled Terminator plugin.

## BUS\_BASE

```
BUS_BASE: Final = 'net.tenshu.Terminator2'
```

Base name of Terminator's D-Bus service and interface.

## BUS\_PATH

```
BUS_PATH: Final = '/net/tenshu/Terminator2'
```

Object path of Terminator's D-Bus service.

## EXTENSION\_INTERFACE

```
EXTENSION_INTERFACE = 'net.tenshu.Terminator2.Extension'
```

D-Bus interface exported by the bundled Terminator plugin.

## EXTENSION\_PATH

```
EXTENSION_PATH = '/net/tenshu/Terminator2/Extension'
```

Object path exported by the bundled Terminator plugin.

## LayoutTree

```
LayoutTree(data: Mapping[str, Any])
```

Inspect one window's layout without making further D-Bus calls.

Snapshots remain unchanged when the live layout changes. Fetch a new tree after a mutation to see the current parents, children, ratios, and focus. Terminal node IDs are their UUIDs. Other node IDs are opaque strings.

Parameters:

- ### **`data`**

  (`Mapping[str, Any]`) –

  Decoded result of the extension's `get_tree` method.

Methods:

- **`get_ancestors`** –

  Return parents from the nearest split or tab through the window.
- **`get_children`** –

  Return children in tab order, left/right order, or above/below order.
- **`get_neighbors`** –

  Return all terminals sharing the requested edge in the same tab.
- **`get_node`** –

  Return a node record; raise `KeyError` if the ID is absent.
- **`get_parent`** –

  Return a node's parent, or `None` for the window root.
- **`get_sibling`** –

  Return the other branch of a split, or `None` outside a split.

Attributes:

- **`focused_uuid`** (`str | None`) –

  UUID of the focused terminal in this window, if any.
- **`nodes`** (`dict[str, dict[str, Any]]`) –

  Node IDs mapped to their layout records.
- **`root`** (`str`) –

  ID of the window node.

### focused\_uuid

```
focused_uuid: str | None = data['focused_uuid']
```

UUID of the focused terminal in this window, if any.

### nodes

```
nodes: dict[str, dict[str, Any]] = {
    name: dict(node) for name, node in data["nodes"].items()
}
```

Node IDs mapped to their layout records.

### root

```
root: str = data['root']
```

ID of the window node.

### get\_ancestors

```
get_ancestors(node_id: str) -> list[dict[str, Any]]
```

Return parents from the nearest split or tab through the window.

### get\_children

```
get_children(node_id: str) -> list[dict[str, Any]]
```

Return children in tab order, left/right order, or above/below order.

### get\_neighbors

```
get_neighbors(
    uuid: str, direction: str
) -> list[dict[str, Any]]
```

Return all terminals sharing the requested edge in the same tab.

Directions are `right`, `left`, `above`, and `below`. Results follow display order along the shared edge. There is no wrapping at tab edges. Rectangles use normalized tab coordinates and ignore separator widths.

Raises:

- `KeyError` –

  The UUID is absent from the snapshot.
- `ValueError` –

  The node is not a terminal, or the direction is invalid.

### get\_node

```
get_node(node_id: str) -> dict[str, Any]
```

Return a node record; raise `KeyError` if the ID is absent.

### get\_parent

```
get_parent(node_id: str) -> dict[str, Any] | None
```

Return a node's parent, or `None` for the window root.

### get\_sibling

```
get_sibling(node_id: str) -> dict[str, Any] | None
```

Return the other branch of a split, or `None` outside a split.

## TerminalExtension

```
TerminalExtension(client: Terminator)
```

Call the bundled plugin and decode its layout queries into Python objects.

Access this client through `Terminator.extension`. Remote operations act on the live layout. Methods on a returned `LayoutTree` use its local snapshot.

Parameters:

- ### **`client`**

  (`Terminator`) –

  Terminator client whose connection the extension will reuse.

Methods:

- **`focus`** –

  Select a terminal's tab and focus its window and shell.
- **`get_ancestors`** –

  Inspect current ancestors from the nearest parent through the window.
- **`get_children`** –

  Inspect current children in display order.
- **`get_neighbors`** –

  Inspect all terminals sharing the requested edge in the current tab.
- **`get_node`** –

  Inspect a node in the current layout.
- **`get_parent`** –

  Inspect the current parent, or return `None` for a window root.
- **`get_sibling`** –

  Inspect the other branch of the current parent split, if any.
- **`get_tree`** –

  Return a local layout snapshot for the window containing this node.
- **`move_node`** –

  Move a terminal or subtree beside another node without restarting shells.
- **`new_tab`** –

  Create a tab with optional `command` and `directory` settings.
- **`rotate_subtree`** –

  Rotate a split `clockwise` or `counterclockwise`, preserving node IDs.
- **`set_split_ratio`** –

  Set the first branch's share of space, strictly between zero and one.
- **`split`** –

  Create a terminal `right`, `left`, `above`, or `below` the source.
- **`split_node`** –

  Add a terminal beside an existing terminal or entire split subtree.
- **`swap_children`** –

  Exchange both branches while keeping the split's divider ratio.

### focus

```
focus(uuid: str) -> None
```

Select a terminal's tab and focus its window and shell.

### get\_ancestors

```
get_ancestors(node_id: str) -> list[dict[str, Any]]
```

Inspect current ancestors from the nearest parent through the window.

### get\_children

```
get_children(node_id: str) -> list[dict[str, Any]]
```

Inspect current children in display order.

### get\_neighbors

```
get_neighbors(
    uuid: str, direction: str
) -> list[dict[str, Any]]
```

Inspect all terminals sharing the requested edge in the current tab.

### get\_node

```
get_node(node_id: str) -> dict[str, Any]
```

Inspect a node in the current layout.

### get\_parent

```
get_parent(node_id: str) -> dict[str, Any] | None
```

Inspect the current parent, or return `None` for a window root.

### get\_sibling

```
get_sibling(node_id: str) -> dict[str, Any] | None
```

Inspect the other branch of the current parent split, if any.

### get\_tree

```
get_tree(uuid: str) -> LayoutTree
```

Return a local layout snapshot for the window containing this node.

### move\_node

```
move_node(
    node_id: str, target_id: str, direction: str
) -> str
```

Move a terminal or subtree beside another node without restarting shells.

Nodes may belong to different tabs or windows. The returned ID denotes the new split enclosing the target and moved node. Empty source splits, tabs, and windows are removed. Moving into one's own subtree is invalid.

### new\_tab

```
new_tab(
    uuid: str, options: Mapping[str, str] | None = None
) -> str
```

Create a tab with optional `command` and `directory` settings.

### rotate\_subtree

```
rotate_subtree(
    node_id: str, direction: str = "clockwise"
) -> str
```

Rotate a split `clockwise` or `counterclockwise`, preserving node IDs.

### set\_split\_ratio

```
set_split_ratio(node_id: str, ratio: float) -> None
```

Set the first branch's share of space, strictly between zero and one.

### split

```
split(
    uuid: str,
    direction: str,
    options: Mapping[str, str] | None = None,
) -> str
```

Create a terminal `right`, `left`, `above`, or `below` the source.

### split\_node

```
split_node(
    node_id: str,
    direction: str,
    options: Mapping[str, str] | None = None,
) -> str
```

Add a terminal beside an existing terminal or entire split subtree.

Omitted launch options inherit from the subtree's first terminal in display order, subject to Terminator's profile inheritance setting.

### swap\_children

```
swap_children(node_id: str) -> None
```

Exchange both branches while keeping the split's divider ratio.

## Terminator

```
Terminator(
    *,
    bus: BusConnection | None = None,
    display: str | None = None,
    bus_name: str | None = None,
)
```

Provide Python methods for Terminator's complete D-Bus interface.

The client keeps one session-bus connection and reuses proxies. Built-in methods send known signatures directly, so they do not need introspection. Plugin interfaces can be discovered and called through dynamic proxies or the generic `call` method.

Parameters:

- ### **`bus`**

  (`BusConnection | None`, default: `None` ) –

  An existing D-Bus connection. A session-bus connection is created when this argument is not set.
- ### **`display`**

  (`str | None`, default: `None` ) –

  GDK display name used to calculate Terminator's D-Bus name. Overrides `TERMINATOR_DBUS_NAME` when specified.
- ### **`bus_name`**

  (`str | None`, default: `None` ) –

  Exact D-Bus service name. Overrides `TERMINATOR_DBUS_NAME` when specified. When both connection settings are unset, a non-empty `TERMINATOR_DBUS_NAME` selects the service before the current desktop display.

Raises:

- `ValueError` –

  Both `display` and `bus_name` were specified.
- `DBusException` –

  The session bus or Terminator service is not available.

Methods:

- **`bg_img`** –

  Set the background image of one terminal.
- **`bg_img_all`** –

  Set the background image of all terminals.
- **`call`** –

  Call an arbitrary method on Terminator or a plugin's D-Bus interface.
- **`discover_interfaces`** –

  Discover exported D-Bus interfaces and create their dynamic proxies.
- **`get_focused_terminal`** –

  Return the focused terminal UUID, if a terminal has focus.
- **`get_interface`** –

  Create a dynamic proxy for an interface exported by Terminator or a plugin.
- **`get_tab`** –

  Return the parent tab identifier of a terminal.
- **`get_tab_title`** –

  Return the parent tab title of a terminal, if it has one.
- **`get_terminals`** –

  Return the UUID of every terminal.
- **`get_window`** –

  Return the parent window UUID of a terminal.
- **`get_window_title`** –

  Return the parent window title of a terminal.
- **`hsplit`** –

  Split a terminal horizontally and return the new terminal UUID.
- **`new_tab`** –

  Create a tab beside a terminal and return the new terminal UUID.
- **`new_tab_cmdline`** –

  Create a tab from serialized Terminator command-line options.
- **`new_window`** –

  Create a window and return its first terminal UUID.
- **`new_window_cmdline`** –

  Create a window from serialized Terminator command-line options.
- **`reload_configuration`** –

  Reload the configuration of all terminals.
- **`set_tab_title`** –

  Set a terminal's parent tab title.
- **`switch_profile`** –

  Switch one terminal to a profile.
- **`switch_profile_all`** –

  Switch all terminals to a profile.
- **`toggle_visibility_cmdline`** –

  Toggle the visibility of every Terminator window.
- **`unhide_cmdline`** –

  Show every hidden Terminator window.
- **`vsplit`** –

  Split a terminal vertically and return the new terminal UUID.

Attributes:

- **`bus_name`** (`str`) –

  Return the D-Bus service and interface name used by this client.
- **`extension`** (`TerminalExtension`) –

  Return a typed client for the bundled terminal and layout extension.

### bus\_name

```
bus_name: str
```

Return the D-Bus service and interface name used by this client.

### extension

```
extension: TerminalExtension
```

Return a typed client for the bundled terminal and layout extension.

### bg\_img

```
bg_img(uuid: str, options: Mapping[str, str]) -> None
```

Set the background image of one terminal.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.
- #### **`options`**

  (`Mapping[str, str]`) –

  Mapping with the image path in the `file` key.

### bg\_img\_all

```
bg_img_all(options: Mapping[str, str]) -> None
```

Set the background image of all terminals.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Mapping with the image path in the `file` key.

### call

```
call(
    method_name: str,
    *args: object,
    interface: str | None = None,
    object_path: str = BUS_PATH,
    signature: str | None = None,
) -> Any
```

Call an arbitrary method on Terminator or a plugin's D-Bus interface.

Parameters:

- #### **`method_name`**

  (`str`) –

  D-Bus method to call.
- #### **`*args`**

  (`object`, default: `()` ) –

  Positional arguments sent to the method.
- #### **`interface`**

  (`str | None`, default: `None` ) –

  D-Bus interface name. Defaults to Terminator's built-in interface.
- #### **`object_path`**

  (`str`, default: `BUS_PATH` ) –

  D-Bus object path exported by the selected Terminator service.
- #### **`signature`**

  (`str | None`, default: `None` ) –

  Input signature. When unset, the proxy uses introspection to find the signature. An empty string declares a method with no inputs.

Returns:

- `Any` –

  The original D-Bus result. Plugin results are not converted or
- `Any` –

  checked for error strings.

Raises:

- `DBusException` –

  The object, interface, or method is unavailable, or the remote method raises an exception.
- `TerminatorError` –

  A built-in terminal creation method returned an `ERROR:` response.

### discover\_interfaces

```
discover_interfaces(
    object_path: str = "/", *, recursive: bool = True
) -> dict[str, dict[str, Interface]]
```

Discover exported D-Bus interfaces and create their dynamic proxies.

Discovery reports interfaces exported by the running Terminator process. It does not list installed or disabled Python plugins. Standard D-Bus and built-in Terminator interfaces are included.

Parameters:

- #### **`object_path`**

  (`str`, default: `'/'` ) –

  Object path where discovery starts. The root path finds plugin objects anywhere in the selected service.
- #### **`recursive`**

  (`bool`, default: `True` ) –

  Follow child objects described by introspection.

Returns:

- `dict[str, dict[str, Interface]]` –

  Object paths mapped to interface names and their dynamic proxies.
- `dict[str, dict[str, Interface]]` –

  Nodes with no interfaces are omitted.

Raises:

- `DBusException` –

  An object cannot be introspected, or the Terminator service is unavailable.
- `ParseError` –

  An object returns invalid XML.

### get\_focused\_terminal

```
get_focused_terminal() -> str | None
```

Return the focused terminal UUID, if a terminal has focus.

### get\_interface

```
get_interface(
    interface: str,
    *,
    object_path: str = BUS_PATH,
    introspect: bool = True,
) -> Interface
```

Create a dynamic proxy for an interface exported by Terminator or a plugin.

Methods are available as attributes on the returned interface. For example, a plugin that exports `new_tab` can be called with `plugin.new_tab(uuid, command)`. These calls return raw D-Bus results.

Parameters:

- #### **`interface`**

  (`str`) –

  D-Bus interface name.
- #### **`object_path`**

  (`str`, default: `BUS_PATH` ) –

  D-Bus object path exported by the selected Terminator service.
- #### **`introspect`**

  (`bool`, default: `True` ) –

  Use introspection to find method signatures. Disable this when every call supplies its own signature.

Returns:

- `Interface` –

  A `dbus.Interface` using the client's existing bus connection.
- `Interface` –

  Proxies for the same path and introspection setting are reused.

Raises:

- `DBusException` –

  The Terminator service is unavailable.

### get\_tab

```
get_tab(uuid: str) -> str | None
```

Return the parent tab identifier of a terminal.

Terminator does not assign UUIDs to tabs. It currently returns an empty string for a terminal in a notebook and no value otherwise.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.

### get\_tab\_title

```
get_tab_title(uuid: str) -> str | None
```

Return the parent tab title of a terminal, if it has one.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.

### get\_terminals

```
get_terminals() -> list[str]
```

Return the UUID of every terminal.

### get\_window

```
get_window(uuid: str) -> str
```

Return the parent window UUID of a terminal.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.

### get\_window\_title

```
get_window_title(uuid: str) -> str
```

Return the parent window title of a terminal.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.

### hsplit

```
hsplit(
    uuid: str, options: Mapping[str, str] | None = None
) -> str
```

Split a terminal horizontally and return the new terminal UUID.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.
- #### **`options`**

  (`Mapping[str, str] | None`, default: `None` ) –

  Optional `execute` command and `title` for the new terminal.

Returns:

- `str` –

  The new terminal UUID.

Raises:

- `TerminatorError` –

  Terminator returned an `ERROR:` response.

### new\_tab

```
new_tab(uuid: str) -> str
```

Create a tab beside a terminal and return the new terminal UUID.

Parameters:

- #### **`uuid`**

  (`str`) –

  UUID of a terminal in the target window.

Returns:

- `str` –

  The new terminal UUID.

Raises:

- `TerminatorError` –

  Terminator returned an `ERROR:` response.

### new\_tab\_cmdline

```
new_tab_cmdline(options: Mapping[str, str]) -> None
```

Create a tab from serialized Terminator command-line options.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Complete option mapping produced by Terminator's command line parser. Keys and values must be strings.

### new\_window

```
new_window() -> str
```

Create a window and return its first terminal UUID.

Raises:

- `TerminatorError` –

  Terminator returned an `ERROR:` response.

### new\_window\_cmdline

```
new_window_cmdline(options: Mapping[str, str]) -> None
```

Create a window from serialized Terminator command-line options.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Complete option mapping produced by Terminator's command line parser. Keys and values must be strings.

### reload\_configuration

```
reload_configuration() -> None
```

Reload the configuration of all terminals.

### set\_tab\_title

```
set_tab_title(
    uuid: str, options: Mapping[str, str]
) -> None
```

Set a terminal's parent tab title.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.
- #### **`options`**

  (`Mapping[str, str]`) –

  Mapping with the new title in the `tab-title` key.

### switch\_profile

```
switch_profile(
    uuid: str, options: Mapping[str, str]
) -> None
```

Switch one terminal to a profile.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.
- #### **`options`**

  (`Mapping[str, str]`) –

  Mapping with the profile name in the `profile` key.

### switch\_profile\_all

```
switch_profile_all(options: Mapping[str, str]) -> None
```

Switch all terminals to a profile.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Mapping with the profile name in the `profile` key.

### toggle\_visibility\_cmdline

```
toggle_visibility_cmdline(
    options: Mapping[str, str],
) -> None
```

Toggle the visibility of every Terminator window.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Serialized command-line options. Terminator currently ignores the values.

### unhide\_cmdline

```
unhide_cmdline(options: Mapping[str, str]) -> None
```

Show every hidden Terminator window.

Parameters:

- #### **`options`**

  (`Mapping[str, str]`) –

  Serialized command-line options. Terminator currently ignores the values.

### vsplit

```
vsplit(
    uuid: str, options: Mapping[str, str] | None = None
) -> str
```

Split a terminal vertically and return the new terminal UUID.

Parameters:

- #### **`uuid`**

  (`str`) –

  Target terminal UUID.
- #### **`options`**

  (`Mapping[str, str] | None`, default: `None` ) –

  Optional `execute` command and `title` for the new terminal.

Returns:

- `str` –

  The new terminal UUID.

Raises:

- `TerminatorError` –

  Terminator returned an `ERROR:` response.

## TerminatorError

```
TerminatorError(method: str, message: str)
```

Bases: `DBusException`

Report a terminal creation failure returned by Terminator.

This exception is also caught by handlers for `dbus.DBusException`.

Parameters:

- ### **`method`**

  (`str`) –

  D-Bus method that failed.
- ### **`message`**

  (`str`) –

  Original response from Terminator, including the `ERROR:` prefix.

Attributes:

- **`message`** (`str`) –

  Original response from Terminator, including the `ERROR:` prefix.
- **`method`** (`str`) –

  D-Bus method that failed.

### message

```
message: str = message
```

Original response from Terminator, including the `ERROR:` prefix.

### method

```
method: str = method
```

D-Bus method that failed.

## get\_bus\_name

```
get_bus_name(display: str | None = None) -> str
```

Return the D-Bus service and interface name for a display.

Terminator appends the MD5 digest of its GDK display name to `net.tenshu.Terminator2`. It removes the screen suffix before it creates the digest. For example, `:0` and `:0.0` use the same D-Bus name.

Parameters:

- ### **`display`**

  (`str | None`, default: `None` ) –

  GDK display name. When unset, `TERMINATOR_DBUS_NAME` is used if non-empty, followed by the current desktop display.

Returns:

- `str` –

  The environment's service name, the display-specific name, or the
- `str` –

  base name when no display is known.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## install\_plugin

```
install_plugin(directory: str | Path | None = None) -> Path
```

Install the bundled plugin in Terminator's plugin directory.

Enable `TerminatorDBusExtension` in Terminator's preferences after installation. The installed file is independent of the Python environment that installs it. Repeated calls update the installed plugin to the bundled version.

Parameters:

- ### **`directory`**

  (`str | Path | None`, default: `None` ) –

  Plugin directory. Defaults to `$XDG_CONFIG_HOME/terminator/plugins`, or `~/.config/terminator/plugins` when the variable is absent or empty.

Returns:

- `Path` –

  The installed plugin path.

Raises:

- `OSError` –

  If the plugin directory or file cannot be written.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `terminator-dbus` or `python -m terminator_dbus`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

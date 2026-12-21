# Terminator D-Bus

[![ci](<https://github.com/pawamoy/terminator-dbus/workflows/ci/badge.svg>)](<https://github.com/pawamoy/terminator-dbus/actions?query=workflow%3Aci>) [![documentation](<https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat>)](<https://pawamoy.github.io/terminator-dbus/>) [![pypi version](<https://img.shields.io/pypi/v/terminator-dbus.svg>)](<https://pypi.org/project/terminator-dbus/>)

Python library to interact with Terminator through D-Bus.

## Installation

```
pip install terminator-dbus
```

With [`uv`](<https://docs.astral.sh/uv/>):

```
uv tool install terminator-dbus
```

`dbus-python` needs the D-Bus development files when no system package or wheel is available.

## Usage

Create one client and reuse it for all calls:

```
from terminator_dbus import Terminator

terminator = Terminator()
terminal = terminator.get_focused_terminal()

if terminal is not None:
    new_terminal = terminator.vsplit(
        terminal,
        {"execute": "htop", "title": "Processes"},
    )
    terminator.switch_profile(new_terminal, {"profile": "work"})
```

The client uses a non-empty `TERMINATOR_DBUS_NAME` by default. If it is absent or empty, the client uses the current X11 or Wayland display. Pass `display` to select a different display:

```
terminator = Terminator(display=":1")
```

Pass `bus_name` when you already know the complete D-Bus service name. Both `bus_name` and `display` override `TERMINATOR_DBUS_NAME`:

```
terminator = Terminator(bus_name="net.tenshu.Terminator2...")
```

Terminal creation methods raise `TerminatorError` when Terminator returns a response that starts with `ERROR:`. Import it from `terminator_dbus`. Its `method` and `message` attributes contain the failed method and original response.

`TerminatorError` is a subclass of `dbus.DBusException`. Catch `dbus.DBusException` to handle connection failures, remote exceptions, and terminal creation errors together.

## Bundled terminal extension

The package includes a reusable Terminator plugin for targeted tabs and splits. It runs inside Terminator and exports an additional D-Bus interface.

Install the plugin:

```
terminator-dbus install-plugin
```

Enable `TerminatorDBusExtension` in Terminator's **Preferences \> Plugins**. Open a terminal to load a newly enabled plugin. After updating an already loaded plugin, restart Terminator.

The command installs a standalone file in `$XDG_CONFIG_HOME/terminator/plugins`, or `~/.config/terminator/plugins` by default. Terminator's Python environment does not need this package. Run the command again after upgrading the package to update the installed plugin.

For a custom plugin directory, use `terminator-dbus install-plugin --directory /path/to/plugins`. Python callers can use `install_plugin(directory=None)`.

Create a proxy for the extension:

```
import os
import shlex

from terminator_dbus import EXTENSION_INTERFACE, EXTENSION_PATH, Terminator

terminator = Terminator()
source_uuid = os.environ.get("TERMINATOR_UUID") or terminator.get_focused_terminal()
extension = terminator.get_interface(
    EXTENSION_INTERFACE,
    object_path=EXTENSION_PATH,
)

if source_uuid is not None:
    terminal = extension.new_tab(
        source_uuid,
        {"command": shlex.join(["my-program", "an argument with spaces"])},
    )
    terminator.set_tab_title(str(terminal), {"tab-title": "My task"})
    extension.split(source_uuid, "right", {"directory": "/home/user/dev/project"})
```

The interface is `net.tenshu.Terminator2.Extension`, at `/net/tenshu/Terminator2/Extension`. Each method returns the new terminal's UUID.

| Method | Input signature | Behavior |
| --- | --- | --- |
| `new_tab(uuid, options)` | `sa{ss}` | Open a tab in the source terminal's window. |
| `split(uuid, direction, options)` | `ssa{ss}` | Create a terminal `right`, `left`, `above`, or `below` the source. |

`options` is a string-to-string dictionary. An empty dictionary selects the defaults.

| Option | Behavior when set | Default |
| --- | --- | --- |
| `directory` | Use this existing directory, with `~` expanded. Relative paths resolve in Terminator's process. | Inherit the terminal being split, or the source terminal for a new tab. |
| `command` | Run this shell command when the terminal starts. Quote arguments with `shlex.join`. | Use Terminator's configured shell or profile command. |

Terminator's `always_split_with_profile` setting controls profile inheritance. The extension restores a zoomed terminal's layout before creating a tab or split. Invalid UUIDs, directories, directions, or option names raise remote D-Bus exceptions.

### Layout trees and traversal

Use `terminator.extension` for a typed client that decodes layout queries into Python objects:

```
import os

from terminator_dbus import Terminator

terminator = Terminator()
extension = terminator.extension
source = os.environ.get("TERMINATOR_UUID") or terminator.get_focused_terminal()

if source is not None:
    tree = extension.get_tree(source)
    node = tree.get_node(source)
    parent = tree.get_parent(source)
    ancestors = tree.get_ancestors(source)
    neighbors = tree.get_neighbors(source, "right")
    print(node["directory"], node["tab"], neighbors)
```

`get_tree` returns a `LayoutTree` snapshot of the node's entire window, including inactive tabs. Its `root` is the window ID. Its `nodes` dictionary maps IDs to node records. Its `focused_uuid` identifies the focused terminal in that window, or is `None`.

A window contains tab nodes. Each tab contains one terminal or split subtree. Each split has two ordered children. Queries report the logical layout while zoomed and preserve zoom, focus, and tab selection. Snapshots omit empty branches and flatten splits with one surviving branch.

| Node fields | Meaning |
| --- | --- |
| `id`, `type`, `parent`, `children` | Node ID, type, parent ID, and ordered child IDs. The root's parent is `None`. |
| `direction` | Position within a parent split: `left`, `right`, `above`, or `below`. Otherwise `None`. |
| `axis`, `ratio` | Split axis: `x` for left/right or `y` for above/below. Ratio is the first child's share of available space. |
| `tab`, `rect` | Containing tab ID and normalized `[x, y, width, height]` rectangle for a terminal or split. Rectangles ignore divider widths. |
| `uuid`, `directory`, `profile`, `focused` | Terminal UUID, current working directory, profile name, and focus state. |
| `index`, `title`, `active` | Tab position, displayed title, and whether the tab is selected. |
| `zoomed` | Whether the window currently shows a zoomed terminal. |

Terminal and window IDs are their existing UUIDs. Split and tab IDs are opaque strings. IDs remain stable through extension reloads, resizing, swaps, rotation, and moves. Collapsing a split or removing a tab or window invalidates its ID.

| Query | Result |
| --- | --- |
| `get_tree(node_id)` | A `LayoutTree` containing the node's window. |
| `get_node(node_id)` | One node record. |
| `get_parent(node_id)` | Parent record, or `None` for a window. |
| `get_children(node_id)` | Child records in display order. Terminals have no children. |
| `get_ancestors(node_id)` | Parent records from the nearest parent through the window. |
| `get_sibling(node_id)` | The other branch of a split, or `None` outside a split. |
| `get_neighbors(uuid, direction)` | All terminals sharing the requested edge, ordered along that edge. |

Call traversal methods on `tree` to use the local snapshot without additional D-Bus calls. Call them on `extension` to query the current layout. Neighbor queries accept `right`, `left`, `above`, and `below`. They exclude corner contacts, other tabs, and wrapping at tab edges.

A sibling can be an entire subtree. For example, a terminal beside a stack of two terminals has one sibling subtree and two right-hand neighbors.

### Layout manipulation

The typed extension client provides these operations:

| Method | Behavior | Result |
| --- | --- | --- |
| `set_split_ratio(node_id, ratio)` | Resize a split. The finite ratio must be strictly between zero and one. | `None` |
| `swap_children(node_id)` | Exchange a split's branches and keep its divider ratio. | `None` |
| `split_node(node_id, direction, options=None)` | Add a terminal beside a terminal or entire split subtree. | New terminal UUID |
| `rotate_subtree(node_id, direction="clockwise")` | Rotate a split subtree `clockwise` or `counterclockwise`. Preserve its node IDs. | Rotated split ID |
| `move_node(node_id, target_id, direction)` | Move a terminal or split subtree beside another node, including across tabs and windows. | New enclosing split ID |
| `focus(uuid)` | Select the terminal's tab and focus its window and shell. | `None` |

Split and move directions are `right`, `left`, `above`, and `below`. `split_node` accepts the same launch options as `split`. For a subtree, omitted settings inherit from its first terminal in display order.

```
parent = tree.get_parent(source)
if parent is not None and parent["type"] == "split":
    extension.set_split_ratio(parent["id"], 0.3)
    extension.swap_children(parent["id"])
    extension.rotate_subtree(parent["id"])
    created = extension.split_node(parent["id"], "below", {"directory": "/home/user/dev/project"})
    extension.move_node(created, source, "right")
    extension.focus(created)
```

Moving and rotating existing nodes preserve their running shell processes. Moves preserve tab titles and order, and remove empty source splits, tabs, and windows. A node cannot move beside itself or into its own descendants.

Mutations restore zoomed layouts before editing. Fetch another snapshot after a mutation to inspect the updated tree. Remote queries and mutations raise `dbus.DBusException` for invalid IDs or arguments. Local traversal raises `KeyError` for missing IDs and `ValueError` for invalid neighbor queries.

Dynamic D-Bus proxies remain available. Their tree queries return JSON strings; the typed client decodes those strings. Tree queries use input signature `s`, except `get_neighbors`, which uses `ss`. Their output signature is `s`.

Mutation input signatures are `sd` for `set_split_ratio`, `s` for `swap_children` and `focus`, `ssa{ss}` for `split_node`, `ss` for `rotate_subtree`, and `sss` for `move_node`. Creation, rotation, and move methods return strings; other mutations have no output.

### Testing with Terminator

The default test suite uses local snapshots and mocked connections. Run the integration tests with real Terminator, `dbus-daemon`, and `Xvfb` installed:

```
TERMINATOR_DBUS_INTEGRATION=1 pytest tests/test_layout_integration.py
```

The tests create a private D-Bus service, display, and configuration. They check layout topology, direction, sizing, focus, zoom, tab identity, and shell process preservation.

## Plugin interfaces

Plugins can export additional D-Bus objects and interfaces in the running Terminator service. The client supports these interfaces through generic calls, dynamic proxies, and discovery.

The examples use `source_uuid` for an existing terminal's UUID, obtained with `terminator.get_focused_terminal()`.

To call a method directly, provide its interface, object path, and input signature:

```
terminal = terminator.call(
    "split",
    source_uuid,
    "right",
    {"directory": "/home/user/dev/project"},
    interface="net.tenshu.Terminator2.Extension",
    object_path="/net/tenshu/Terminator2/Extension",
    signature="ssa{ss}",
)
```

The default interface and object path select Terminator's built-in API. An explicit signature skips introspection. If `signature` is unset, the proxy obtains input signatures through introspection. Use `signature=""` for methods with no inputs.

To call several methods on the same plugin, create a dynamic interface proxy:

```
plugin = terminator.get_interface(
    "net.tenshu.Terminator2.Extension",
    object_path="/net/tenshu/Terminator2/Extension",
)
terminal = plugin.split(source_uuid, "right", {"directory": "/home/user/dev/project"})
```

Proxy methods use introspection to obtain their signatures. Pass `introspect=False` to `get_interface` if each call supplies its own `signature`. The client reuses its bus connection and caches proxies by object path and introspection setting.

To find exported interfaces and create their proxies, inspect the running service:

```
interfaces = terminator.discover_interfaces()
plugin = interfaces["/net/tenshu/Terminator2/Extension"][
    "net.tenshu.Terminator2.Extension"
]
terminal = plugin.split(source_uuid, "right", {"directory": "/home/user/dev/project"})
```

Discovery starts at `/` and follows child objects. Provide an object path to limit its scope, or use `recursive=False` to inspect one object. Results include standard D-Bus interfaces and Terminator's built-in interface.

Discovery finds exported D-Bus interfaces; it does not list installed, enabled, or disabled Python plugins. Terminator's built-in D-Bus API does not expose that plugin metadata. Plugins must be enabled and export an interface for their methods to be callable.

Generic calls preserve plugin results, including strings that start with `ERROR:`. Calls to built-in terminal creation methods still raise `TerminatorError`. Methods called directly on a dynamic proxy return raw D-Bus results. Remote D-Bus exceptions propagate in all three APIs.

## D-Bus interface

This package follows the interface in [Terminator 2.1.6 `ipc.py`](<https://github.com/gnome-terminator/terminator/blob/v2.1.6/terminatorlib/ipc.py>).

- Base service and interface name: `net.tenshu.Terminator2`
- Object path: `/net/tenshu/Terminator2`
- Display-specific name: the base name followed by the MD5 digest of the GDK display name

Terminator removes the screen suffix before it creates the digest. Thus, `:0` and `:0.0` use the same service name.

The `Terminator` class exposes every method in the service:

| Python method | D-Bus input | Purpose | Result |
| --- | --- | --- | --- |
| `new_window_cmdline(options)` | `a{ss}` | Create a window from serialized command-line options. | `None` |
| `new_tab_cmdline(options)` | `a{ss}` | Create a tab from serialized command-line options. | `None` |
| `toggle_visibility_cmdline(options)` | `a{ss}` | Toggle all window visibility. | `None` |
| `unhide_cmdline(options)` | `a{ss}` | Show all hidden windows. | `None` |
| `new_window()` | empty | Create a window. | New terminal UUID |
| `new_tab(uuid)` | `v` | Create a tab in a terminal's window. | New terminal UUID |
| `reload_configuration()` | empty | Reload configuration for all terminals. | `None` |
| `bg_img_all(options)` | `v` | Set all background images from the `file` option. | `None` |
| `bg_img(uuid, options)` | `vv` | Set one background image from the `file` option. | `None` |
| `hsplit(uuid, options=None)` | `vv` | Split a terminal horizontally. | New terminal UUID |
| `vsplit(uuid, options=None)` | `vv` | Split a terminal vertically. | New terminal UUID |
| `get_terminals()` | empty | Get all terminal UUIDs. | `list[str]` |
| `get_focused_terminal()` | empty | Get the focused terminal UUID. | `str \\| None` |
| `get_window(uuid)` | `v` | Get a terminal's window UUID. | `str` |
| `get_window_title(uuid)` | `v` | Get a terminal's window title. | `str` |
| `get_tab(uuid)` | `v` | Get a terminal's tab identifier. | `str \\| None` |
| `get_tab_title(uuid)` | `v` | Get a terminal's tab title. | `str \\| None` |
| `set_tab_title(uuid, options)` | `vv` | Set a tab title from the `tab-title` option. | `None` |
| `switch_profile(uuid, options)` | `vv` | Set one profile from the `profile` option. | `None` |
| `switch_profile_all(options)` | `v` | Set all profiles from the `profile` option. | `None` |

Terminator does not assign identifiers to tabs. Its `get_tab` method returns an empty string for a terminal in a notebook.

The four `*_cmdline` methods require string-to-string dictionaries. The window and tab creation methods require the complete option mapping from Terminator's command-line parser.

Terminator does not declare D-Bus output signatures. `dbus-python` infers each output signature from the value returned by the service method.

## Sponsors

**Bronze sponsors**

[![Nixtla](<https://www.nixtla.io/img/logo/full-black.svg>)](<https://www.nixtla.io/>)

---

[![tiangolo](<https://avatars.githubusercontent.com/u/1326112?u=cb5d06e73a9e1998141b1641aa88e443c6717651&v=4>)](<https://github.com/tiangolo>) [![kolenaIO](<https://avatars.githubusercontent.com/u/77010818?v=4>)](<https://github.com/kolenaIO>) [![rstudio-sponsorship](<https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&v=4>)](<https://github.com/rstudio-sponsorship>) [![BenHammersley](<https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&v=4>)](<https://github.com/BenHammersley>) [![samuelcolvin](<https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&v=4>)](<https://github.com/samuelcolvin>) [![machow](<https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&v=4>)](<https://github.com/machow>) [![analog-cbarber](<https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&v=4>)](<https://github.com/analog-cbarber>) [![trevorWieland](<https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&v=4>)](<https://github.com/trevorWieland>) [![femtomc](<https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&v=4>)](<https://github.com/femtomc>) [![butterlyn](<https://avatars.githubusercontent.com/u/53323535?v=4>)](<https://github.com/butterlyn>) [![livingbio](<https://avatars.githubusercontent.com/u/10329983?v=4>)](<https://github.com/livingbio>) [![NemetschekAllplan](<https://avatars.githubusercontent.com/u/912034?v=4>)](<https://github.com/NemetschekAllplan>) [![15r10nk](<https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&v=4>)](<https://github.com/15r10nk>) [![rodolphebarbanneau](<https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&v=4>)](<https://github.com/rodolphebarbanneau>) [![RapidataAI](<https://avatars.githubusercontent.com/u/104209891?v=4>)](<https://github.com/RapidataAI>) [![theSymbolSyndicate](<https://avatars.githubusercontent.com/u/111542255?v=4>)](<https://github.com/theSymbolSyndicate>) [![cmarqu](<https://avatars.githubusercontent.com/u/360986?v=4>)](<https://github.com/cmarqu>) [![ChargeStorm](<https://avatars.githubusercontent.com/u/26000165?v=4>)](<https://github.com/ChargeStorm>) [![charmed-kubernetes](<https://github.com/charmed-kubernetes.png>)](<https://github.com/charmed-kubernetes>) [![canonical](<https://github.com/canonical.png>)](<https://github.com/canonical>) [![roboflow](<https://avatars.githubusercontent.com/u/53104118?v=4>)](<https://github.com/roboflow>) [![Cusp-AI](<https://avatars.githubusercontent.com/u/178170649?v=4>)](<https://github.com/Cusp-AI>) [![ofek](<https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&v=4>)](<https://github.com/ofek>) [![activeloopai](<https://avatars.githubusercontent.com/u/34816118?v=4>)](<https://github.com/activeloopai>) [![MarcoGorelli](<https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&v=4>)](<https://github.com/MarcoGorelli>) [![ssbarnea](<https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&v=4>)](<https://github.com/ssbarnea>) [![ramnes](<https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&v=4>)](<https://github.com/ramnes>) [![getsentry](<https://github.com/getsentry.png>)](<https://github.com/getsentry>) [![tlambert03](<https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&v=4>)](<https://github.com/tlambert03>) [![EricJayHartman](<https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&v=4>)](<https://github.com/EricJayHartman>) [![square](<https://github.com/square.png>)](<https://github.com/square>) [![blakeNaccarato](<https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&v=4>)](<https://github.com/blakeNaccarato>) [![block](<https://github.com/block.png>)](<https://github.com/block>) [![doublegate](<https://github.com/doublegate.png>)](<https://github.com/doublegate>) [![tiendil](<https://github.com/tiendil.png>)](<https://github.com/tiendil>) [![bsoyka](<https://github.com/bsoyka.png>)](<https://github.com/bsoyka>)

And 4 more private sponsors.

### Past sponsors

[![pydantic](<https://avatars.githubusercontent.com/u/110818415?v=4>)](<https://github.com/pydantic>) [![Quansight-Labs](<https://avatars.githubusercontent.com/u/42948208?v=4>)](<https://github.com/Quansight-Labs>) [![squidfunk](<https://avatars.githubusercontent.com/u/932156?u=0253600adee0250b25f0cca6681da25e839197b3&v=4>)](<https://github.com/squidfunk>) [![logfire](<https://avatars.githubusercontent.com/u/54740855?v=4>)](<https://github.com/logfire>) [![siemens](<https://avatars.githubusercontent.com/u/624020?v=4>)](<https://github.com/siemens>) [![github](<https://avatars.githubusercontent.com/u/9919?v=4>)](<https://github.com/github>) [![schlich](<https://avatars.githubusercontent.com/u/21191435?u=6f1240adb68f21614d809ae52d66509f46b1e877&v=4>)](<https://github.com/schlich>) [![strawberry-graphql](<https://avatars.githubusercontent.com/u/48071860?v=4>)](<https://github.com/strawberry-graphql>) [![willmcgugan](<https://avatars.githubusercontent.com/u/554369?u=1c943ad52c5b7eb8b04a217c69c1f43eeb7c915c&v=4>)](<https://github.com/willmcgugan>) [![medecau](<https://avatars.githubusercontent.com/u/59870?u=f9341c95adaba780828162fd4c7442357ecfcefa&v=4>)](<https://github.com/medecau>) [![okio-ai](<https://avatars.githubusercontent.com/u/126168518?v=4>)](<https://github.com/okio-ai>) [![laenan8466](<https://avatars.githubusercontent.com/u/21331242?v=4>)](<https://github.com/laenan8466>) [![OdinManiac](<https://avatars.githubusercontent.com/u/22727172?u=36ab20970f7f52ae8e7eb67b7fcf491fee01ac22&v=4>)](<https://github.com/OdinManiac>) [![cmclaughlin](<https://avatars.githubusercontent.com/u/1061109?u=ddf6eec0edd2d11c980f8c3aa96e3d044d4e0468&v=4>)](<https://github.com/cmclaughlin>) [![blaisep](<https://avatars.githubusercontent.com/u/254456?u=97d584b7c0a6faf583aa59975df4f993f671d121&v=4>)](<https://github.com/blaisep>) [![cdwilson](<https://avatars.githubusercontent.com/u/14631?v=4>)](<https://github.com/cdwilson>) [![Alphadelta14](<https://avatars.githubusercontent.com/u/480845?u=31105ab93bb57b93246c9f34a7cb5b7206cc3753&v=4>)](<https://github.com/Alphadelta14>) [![leodevian](<https://avatars.githubusercontent.com/u/167141781?v=4>)](<https://github.com/leodevian>) [![lovelydinosaur](<https://avatars.githubusercontent.com/u/647359?u=e576143c4bc15fc44c9bf42f04ff92f4fdc5955f&v=4>)](<https://github.com/lovelydinosaur>) [![wrath-codes](<https://avatars.githubusercontent.com/u/90050913?u=bef82e844613b6ccb314960aea632482e7726e80&v=4>)](<https://github.com/wrath-codes>) [![wu-vincent](<https://avatars.githubusercontent.com/u/8433134?u=6c5797ac4f8b471c720bdc5567ead61a29c4f4f6&v=4>)](<https://github.com/wu-vincent>) [![NyckelAI](<https://avatars.githubusercontent.com/u/78180924?v=4>)](<https://github.com/NyckelAI>) [![matankley](<https://avatars.githubusercontent.com/u/69151308?u=1e60a6427a3d3a3deb34b2f558c8baa42b1a8d68&v=4>)](<https://github.com/matankley>) [![axgkl](<https://avatars.githubusercontent.com/u/9989548?u=72369271dc6c959ac4b6fa433b12184a852a750f&v=4>)](<https://github.com/axgkl>) [![SuperCowPowers](<https://avatars.githubusercontent.com/u/6900187?v=4>)](<https://github.com/SuperCowPowers>) [![ipseitas](<https://avatars.githubusercontent.com/u/171422617?u=3d2af8f411cd195660140279be305d22b7980243&v=4>)](<https://github.com/ipseitas>) [![plotly](<https://avatars.githubusercontent.com/u/5997976?v=4>)](<https://github.com/plotly>) [![cs01](<https://avatars.githubusercontent.com/u/5715368?u=fa936e2b6e847041f343c83d2a7617c94ddc14c7&v=4>)](<https://github.com/cs01>) [![KC3ZVD](<https://avatars.githubusercontent.com/u/182820472?v=4>)](<https://github.com/KC3ZVD>) [![loopj](<https://avatars.githubusercontent.com/u/104009?u=da80977f49379090c2cc4fc906e8b2bae8442475&v=4>)](<https://github.com/loopj>) [![mmacy](<https://avatars.githubusercontent.com/u/13394541?u=249831ba65120ef578c4c94749a08830d4eece5e&v=4>)](<https://github.com/mmacy>) [![chrieke](<https://avatars.githubusercontent.com/u/12833517?u=83e50879588e6ee792bd4783cd12b89bbcbe2c0b&v=4>)](<https://github.com/chrieke>) [![squashed-migrations](<https://avatars.githubusercontent.com/u/78602249?v=4>)](<https://github.com/squashed-migrations>) [![patrick91](<https://avatars.githubusercontent.com/u/667029?u=e35958a75ac1f99c81b4bc99e22db8cd665ae7f0&v=4>)](<https://github.com/patrick91>) [![Investigamer](<https://avatars.githubusercontent.com/u/92750180?u=3fbd2ac0f30e2e27f36a02c82bc9b70594db5741&v=4>)](<https://github.com/Investigamer>) [![PGijsbers](<https://avatars.githubusercontent.com/u/15890747?u=196ad33413bb6ac3f04a1e0c51a3afd57ff625d1&v=4>)](<https://github.com/PGijsbers>) [![ma7dev](<https://avatars.githubusercontent.com/u/17136125?u=2612961eeb65d8d06125af49b27ee191a2c03d26&v=4>)](<https://github.com/ma7dev>) [![EvieePy](<https://avatars.githubusercontent.com/u/29671945?u=d4e0dbe6baacabc42d08c8d53a85b0ac0f15fb65&v=4>)](<https://github.com/EvieePy>) [![RafaelWO](<https://avatars.githubusercontent.com/u/38643099?u=56c676f024667ee416dc8b1cdf0c2611b9dc994f&v=4>)](<https://github.com/RafaelWO>) [![gamer-6969](<https://avatars.githubusercontent.com/u/78274246?v=4>)](<https://github.com/gamer-6969>) [![jonghwanhyeon](<https://avatars.githubusercontent.com/u/1588996?u=dc49a5d887be7132111b6ca3d847eff0c4c05e8a&v=4>)](<https://github.com/jonghwanhyeon>) [![karolzlot](<https://avatars.githubusercontent.com/u/11590960?v=4>)](<https://github.com/karolzlot>) [![KyleKing](<https://avatars.githubusercontent.com/u/3784339?u=59f8cc4f32bd1a7975775b985e3bee10bfc009d4&v=4>)](<https://github.com/KyleKing>) [![mqje](<https://avatars.githubusercontent.com/u/26004843?v=4>)](<https://github.com/mqje>) [![tarsil](<https://avatars.githubusercontent.com/u/11027931?u=854cfdb91508a0663fea4dfddefa31a451cac2aa&v=4>)](<https://github.com/tarsil>) [![Mai0313](<https://avatars.githubusercontent.com/u/21039366?u=289566de49000eb197676adebe4a8d49a3d2b29b&v=4>)](<https://github.com/Mai0313>) [![EdDanileyko](<https://avatars.githubusercontent.com/u/22099635?u=4adcc37fa34581a147ea00036201850ebf2a7ad6&v=4>)](<https://github.com/EdDanileyko>) [![yourkin](<https://avatars.githubusercontent.com/u/178984?u=b43a7e5f8818f7d9083d3b110118d9c27d48a794&v=4>)](<https://github.com/yourkin>) [![bskinn](<https://github.com/bskinn.png>)](<https://github.com/bskinn>) [![mega-jpg](<https://github.com/mega-jpg.png>)](<https://github.com/mega-jpg>) [![niccokunzmann](<https://github.com/niccokunzmann.png>)](<https://github.com/niccokunzmann>) [![vinogradovkonst](<https://github.com/vinogradovkonst.png>)](<https://github.com/vinogradovkonst>) [![ragingenby](<https://github.com/ragingenby.png>)](<https://github.com/ragingenby>) [![ozeranskii](<https://github.com/ozeranskii.png>)](<https://github.com/ozeranskii>) [![xerrion](<https://github.com/xerrion.png>)](<https://github.com/xerrion>) [![dabrowski-adam](<https://github.com/dabrowski-adam.png>)](<https://github.com/dabrowski-adam>) [![matias-ceau](<https://github.com/matias-ceau.png>)](<https://github.com/matias-ceau>) [![brittek](<https://github.com/brittek.png>)](<https://github.com/brittek>) [![carterperez-dev](<https://github.com/carterperez-dev.png>)](<https://github.com/carterperez-dev>) [![Kaveesha-Induwara](<https://avatars.githubusercontent.com/u/72741520?u=a96adc5e2a5b9b4b8800bb707f10ae5f2a9b7c4a&v=4>)](<https://github.com/Kaveesha-Induwara>)

And 22 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*

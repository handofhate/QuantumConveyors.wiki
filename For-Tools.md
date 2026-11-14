# For Tools

Quantum Conveyors has a public `HandleHttp(method, path, query, body)` on its plugin class, for mods that serve HTTP and
pass requests on to plugins, such as [LunarLink](https://swheettaos.github.io/lunarlink/) (`http://127.0.0.1:8765/`). Nothing calls it on its own.
Reads are **GET**; changes are **POST** and work **on the host only**, as in the menu. Every answer is JSON; a refused
change answers `{"ok": false, "reason": "..."}`.

The same list, searchable: **[the API page](https://handofhate.github.io/QuantumConveyors/api.html)**.

```bash
A=127.0.0.1:8765
curl -s $A/quantum                         # the summary
curl -s "$A/quantum/flow?minutes=5"        # which channels moved capsules, and which receivers didn't
```

## Recipes

**Find a stalled line.** `GET /quantum/flow?minutes=5`: a channel with `"moved": 0`, or receivers in
`idleReceivers` (marked "(no belt)" when one has no belt), points at the line to look at.

**Wire a new line.** `POST /quantum/channels/create?name=Iron-Line-3` (filed into Iron > Line), then
`GET /quantum/adapters` for the new adapters' ids, and `POST /quantum/adapters/modify?id=&channel=` for each.

**Tidy an old base.** `POST /quantum/groups/convert` files every ungrouped build-named channel into groups.

## Every request

| Request | What it does |
|---|---|
| **Overview** | |
| [`GET /quantum`](#get-quantum) | Summary: channels, groups, inputs, outputs, capsules pending, auto group, the status line |
| [`GET /quantum/flow`](#get-quantumflow) | Per channel: capsules moved in the last minutes (up to 10), and the receivers that placed none |
| **Channels** | |
| [`GET /quantum/channels`](#get-quantumchannels) | Every channel: id, name, short name, group (id and path), outputs, inputs |
| [`POST /quantum/channels/create`](#post-quantumchannelscreate) | A new channel; without group= a build name like Iron-Line-2 is filed into its group (host only) |
| [`POST /quantum/channels/modify`](#post-quantumchannelsmodify) | name= renames; group= moves it into a group (group= empty: out of every group) (host only) |
| [`POST /quantum/channels/remove`](#post-quantumchannelsremove) | Delete a channel (host only) |
| **Adapters** | |
| [`GET /quantum/adapters`](#get-quantumadapters) | Every adapter: id, kind, role, position, channel (id and name), attached to a belt |
| [`POST /quantum/adapters/modify`](#post-quantumadaptersmodify) | Put an adapter on a channel; channel= empty takes it off (host only) |
| **Groups** | |
| [`GET /quantum/groups`](#get-quantumgroups) | Every group: id, name, parent, path, channels and adapters in it |
| [`POST /quantum/groups/create`](#post-quantumgroupscreate) | A new group (parent= empty or left out: top level) (host only) |
| [`POST /quantum/groups/modify`](#post-quantumgroupsmodify) | name= renames; parent= moves it (empty: top level) (host only) |
| [`POST /quantum/groups/remove`](#post-quantumgroupsremove) | Delete a group; its channels and groups move up a level (host only) |
| [`POST /quantum/groups/convert`](#post-quantumgroupsconvert) | File every ungrouped build-named channel into groups (host only) |

## Overview

### `GET /quantum`

A summary of the whole Quantum network: how many channels, groups, outputs and inputs there are, how many capsules are waiting at Quantum Inputs, whether Auto Group is on, and the one-line status the log shows.

**What it's for:** A quick health check from a script or dashboard: is the mod running, how big is the network, are capsules piling up (`pending`).

**Example**

```http
GET /quantum
```

**Answer**

```json
{"ok": true, "channels": 12, "groups": 3, "outputs": 18, "inputs": 22, "pending": 4, "autoGroup": true,
 "status": "Quantum networks: 12, 18 output(s), 22 input(s), 4 pending"}
```

**Notes**

- `outputs` are the station-end adapters that put capsules on a belt; `inputs` take capsules off a belt's end.
- `pending` is capsules waiting at Quantum Inputs for a channel with room.

### `GET /quantum/flow`

Per channel: how many capsules it moved in the last few minutes, its outputs and inputs, and the receiving adapters that placed nothing in that time (with "(no belt)" when one has no belt attached).

**What it's for:** Find a stalled line: a channel with `moved: 0`, or receivers in `idleReceivers`, usually means a full or missing belt at the far end, or nothing feeding it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `minutes` | number | 5 | How far back to look, from 0.1 up to 10 minutes |

**Example**

```http
GET /quantum/flow?minutes=5
```

**Answer**

```json
{"ok": true, "minutes": 5, "channels": [
  {"id": "channel-1", "name": "Iron > Line > 2", "moved": 340, "outputs": 1, "inputs": 2, "idleReceivers": []},
  {"id": "channel-4", "name": "Copper", "moved": 0, "outputs": 1, "inputs": 1, "idleReceivers": ["45012 (no belt)"]}]}
```

## Channels

### `GET /quantum/channels`

Every channel: its id, its full name (with its groups, "Iron > Line > 2"), its short name, the group it's in (id and path), and how many outputs and inputs are on it.

**What it's for:** The list behind any tool that shows or changes channels, and the `channel` ids every channel and adapter change needs.

**Example**

```http
GET /quantum/channels
```

**Answer**

```json
{"ok": true, "channels": [
  {"id": "channel-1", "name": "Iron > Line > 2", "short": "2", "group": "g3", "groupPath": "Iron > Line", "outputs": 1, "inputs": 2},
  {"id": "channel-2", "name": "Spare", "short": "Spare", "group": null, "groupPath": "", "outputs": 0, "inputs": 0}]}
```

### `POST /quantum/channels/create`

A new channel. With `group=` it's made inside that group and named `name`. Without `group=`, a build-style name such as `Iron-Line-2` is filed into its groups (Iron > Line, as "2"), the same as Auto Group does; any other name is just the channel's name.

**What it's for:** Setting up a base from a script: make a channel per production line, then put adapters on it with `/quantum/adapters/modify`.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The channel's name, or a build name to file into groups |
| `group` | group id | - | Make it inside this group (as `/quantum/groups` lists it) |

**Example**

```http
POST /quantum/channels/create?name=Iron-Line-2
```

**Answer**

```json
{"ok": true, "channel": "channel-7", "name": "Iron > Line > 2", "group": "g3"}
```

**Errors**

- `only the host can create channels`, or `no group … , or not the host`: run it on the host's game.

### `POST /quantum/channels/modify`

Rename a channel (`name=`), move it into a group (`group=`), or both. `group=` empty takes it out of every group.

**What it's for:** Tidying a network from a script: rename channels after a rebuild, or file them into groups.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `channel` | channel id | - | The channel (required) |
| `name` | text | - | Its new name |
| `group` | group id | - | Move it into this group; empty: out of every group |

**Example**

```http
POST /quantum/channels/modify?channel=channel-2&name=Spare%20iron&group=g1
```

**Answer**

```json
{"ok": true, "reason": null}
```

**Errors**

- `channel= is required`
- `give name= to rename, or group= to move it`
- `ok: false` when the channel or group doesn't exist, or this isn't the host.

### `POST /quantum/channels/remove`

Delete a channel. Its adapters are left without a channel.

**What it's for:** Cleaning up channels nothing uses any more (`outputs` and `inputs` both 0 in `/quantum/channels`).

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `channel` | channel id | - | The channel to delete |

**Example**

```http
POST /quantum/channels/remove?channel=channel-2
```

**Answer**

```json
{"ok": true, "reason": null}
```

## Adapters

### `GET /quantum/adapters`

Every Quantum adapter: its structure id, building kind, role (an output at the station end, or an input at the machine end), position, its channel (id and name), and whether it's attached to a belt.

**What it's for:** Finding adapters that aren't on a channel or aren't attached to a belt, or the `id` to put one on a channel.

**Example**

```http
GET /quantum/adapters
```

**Answer**

```json
{"ok": true, "adapters": [
  {"id": 45010, "kind": 812, "role": "out (station end)", "pos": [12.4, 1992.1, -5.2], "channel": "channel-1", "channelName": "Iron > Line > 2", "attached": true},
  {"id": 45012, "kind": 811, "role": "in (machine end)", "pos": [40.1, 1991.8, 3.7], "channel": null, "channelName": null, "attached": false}]}
```

**Notes**

- `id` is the adapter's structure id, the same id other building tools use.
- `attached` is always true for outputs.

### `POST /quantum/adapters/modify`

Put an adapter on a channel, or take it off one with `channel=` empty: the same as Assign and Unassign in the adapter's menu.

**What it's for:** Wiring a base from a script: after building the adapters, put each on its line's channel.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | structure id | - | The adapter (required) |
| `channel` | channel id | - | The channel to put it on (required); empty takes it off |

**Example**

```http
POST /quantum/adapters/modify?id=45012&channel=channel-1
```

**Answer**

```json
{"ok": true, "reason": null, "channel": "channel-1"}
```

**Errors**

- `id= is required (an adapter's structure id)`
- `channel= is required (empty takes the adapter off its channel)`

## Groups

### `GET /quantum/groups`

Every group (folder): its id, name, parent, full path, and how many channels and adapters are inside it, counting its sub-groups.

**What it's for:** Showing the menu's folder tree in a tool, or finding the `group` id for a channel or group change.

**Example**

```http
GET /quantum/groups
```

**Answer**

```json
{"ok": true, "groups": [
  {"id": "g1", "name": "Iron", "parent": null, "path": "Iron", "channels": 3, "adapters": 7},
  {"id": "g3", "name": "Line", "parent": "g1", "path": "Iron > Line", "channels": 2, "adapters": 4}]}
```

### `POST /quantum/groups/create`

A new group, at the top level or inside `parent`.

**What it's for:** Building a folder layout from a script before filing channels into it.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The group's name (required) |
| `parent` | group id | - | Make it inside this group; empty or left out: top level |

**Example**

```http
POST /quantum/groups/create?name=Copper
```

**Answer**

```json
{"ok": true, "group": "g4", "path": "Copper"}
```

**Errors**

- `name= is required`
- `couldn't create it (no such parent, or not the host)`

### `POST /quantum/groups/modify`

Rename a group (`name=`), move it under another group (`parent=`), or both. `parent=` empty moves it to the top level.

**What it's for:** Reorganising the folder tree from a script.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `group` | group id | - | The group (required) |
| `name` | text | - | Its new name |
| `parent` | group id | - | Move it inside this group; empty: top level |

**Example**

```http
POST /quantum/groups/modify?group=g3&parent=
```

**Answer**

```json
{"ok": true, "reason": null}
```

**Errors**

- `group= is required`
- `give name= to rename, or parent= to move it`

### `POST /quantum/groups/remove`

Delete a group. Its channels and sub-groups move up a level; no channel is deleted.

**What it's for:** Flattening a folder you no longer need.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `group` | group id | - | The group to delete |

**Example**

```http
POST /quantum/groups/remove?group=g3
```

**Answer**

```json
{"ok": true, "reason": null}
```

### `POST /quantum/groups/convert`

Files every channel that's outside a group and has a build-style name (such as `Iron-Line-2`) into its groups, as Auto Group would have if it had been on when they were made. Answers how many were filed.

**What it's for:** A one-off tidy-up of an older base whose channels were made before Auto Group.

Changes the game, on the host only: the mod serving it may need its writes allowed (LunarLink: the `allow-writes` file).

**Example**

```http
POST /quantum/groups/convert
```

**Answer**

```json
{"ok": true, "filed": 9}
```

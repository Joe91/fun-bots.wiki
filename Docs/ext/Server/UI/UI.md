# UI (Class)

 > **File**: [UI.lua](#) | **Directory**: [/ext/Server/UI](#) | **Source:** [https://github.com/Joe91/fun-bots/blob/master/ext/Server/UI/UI.lua](https://github.com/Joe91/fun-bots/blob/master/ext/Server/UI/UI.lua)
---
### Overview 
| Method | Returns |
| ------ | ------- |
| **[Constructor](#Constructor)**() |  |
| **[GetView](#GetView)**([name](#GetView.name): `string`) | [View](#View) I [nil](#nil) |
| **[GetDialog](#GetDialog)**([name](#GetDialog.name): `string`) | [Dialog](#Dialog) I [nil](#nil) |
| `private` **[__boot](#__boot)**() |  |
| `private` **[__update](#__update)**() |  |
| `private` **[__action](#__action)**([player](#__action.player): [Player](#), [type](#__action.type): `string`, [destination](#__action.destination): `string`, [action](#__action.action): `string`, [data](#__action.data): `table`) |  |
| **[Send](#Send)**([component](#Send.component): `string`, [receiver](#Send.receiver): [Player](#), [action](#Send.action): `string`, [object](#Send.object): `table`) |  |
### Methods 
---

### `Constructor` {#Constructor}

---

> **Constructor**()


### `GetView` {#GetView}

---

> **GetView**([name](#GetView.name): `string`): [View](#View) | [nil](#nil)

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **name** <a name="GetView.name"></a> | `string` | Name of the view to get |


#### Returns

This Method returns [View](#View) or [nil](#nil)
### `GetDialog` {#GetDialog}

---

> **GetDialog**([name](#GetDialog.name): `string`): [Dialog](#Dialog) | [nil](#nil)

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **name** <a name="GetDialog.name"></a> | `string` | Name of the dialog to get |


#### Returns

This Method returns [Dialog](#Dialog) or [nil](#nil)
### `__boot` {#__boot}

---

>  `private` **__boot**()


### `__update` {#__update}

---

>  `private` **__update**()


### `__action` {#__action}

---

>  `private` **__action**([player](#__action.player): [Player](#), [type](#__action.type): `string`, [destination](#__action.destination): `string`, [action](#__action.action): `string`, [data](#__action.data): `table`)

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **player** <a name="__action.player"></a> | [Player](#) | The player object that performs the action |
| **type** <a name="__action.type"></a> | `string` | The component type for the target |
| **destination** <a name="__action.destination"></a> | `string` | The target for which the action is intended |
| **action** <a name="__action.action"></a> | `string` | The action performed by the player |
| **data** <a name="__action.data"></a> | `table` | The data to be used in the action |



### `Send` {#Send}

---

> **Send**([component](#Send.component): `string`, [receiver](#Send.receiver): [Player](#), [action](#Send.action): `string`, [object](#Send.object): `table`)

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **component** <a name="Send.component"></a> | `string` | The component to be addressed in the action |
| **receiver** <a name="Send.receiver"></a> | [Player](#) | The recipient who is to receive the action |
| **action** <a name="Send.action"></a> | `string` | The action to be performed at the recipient |
| **object** <a name="Send.object"></a> | `table` | The data to be used in the action |



If you contribute to `fun-bots` please don't use the `SQL` library of `Venice Unleashed` directly. We provide our own class named `Database` (`ext/Server/Database.lua`, server side only); it writes to the `mod.db` of the mod.

```lua
local m_Database = require('Database')
```

Field types: `DatabaseField.ID`, `Text`, `PrimaryText` (unique text), `Integer`, `Float`, `Boolean`, `Time`, `NULL`.

### :boom: Create a Database-Table
```lua
m_Database:CreateTable('TestName', {
	DatabaseField.ID,
	DatabaseField.Text,
	DatabaseField.Integer,
	DatabaseField.Time
}, {
	'ID',
	'Key',
	'Value',
	'Time'
})
```

### :heavy_plus_sign: Insert an Entry to the Database-Table
```lua
local s_LastId = m_Database:Insert('TestName', {
	ID = DatabaseField.NULL,
	Key = 'Hello',
	Value = 'World',
	Time = m_Database:Now()
})
```

### :pencil2: Update an Entry
The third argument names the field to match; its value is taken from the parameters.
```lua
m_Database:Update('TestName', {
	Key = 'Hello',
	Value = 'Universe'
}, 'Key')
```

### :heavy_multiplication_x: Delete an Entry on the Database-Table
```lua
m_Database:Delete('TestName', {
	ID = 0
})
```

### :page_facing_up: Fetch a single Record from the Database-Table
```lua
local s_Single = m_Database:Single('SELECT * FROM `TestName` WHERE `Key`=' .. m_Database:Quote('Hello'))
```

### :book: Fetch all Records from the Database-Table
```lua
local s_All = m_Database:Fetch('SELECT * FROM `TestName` WHERE `Key`=' .. m_Database:Quote('Hello'))
```

`m_Database:Query(query)` runs any other statement, `m_Database:GetError()` returns the last error. Always pass values from players through `m_Database:Quote()`.

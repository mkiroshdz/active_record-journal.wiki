# Implicit

The configured models automatically generate records in the entries model when the CRUDs are triggered.

### Setup

1. Follow [setup steps](https://github.com/mkiroshdz/active_record-journal/wiki/Setup)
2. Set `ActiveRecord::Journal.configuration.autorecording_enabled = true`

# Explicit

The configured models will only track the actions defined in ActiveRecord::Journal.tag or ActiveRecord::Journal.context.

### Setup
1. Follow [setup steps](https://github.com/mkiroshdz/active_record-journal/wiki/Setup)
2. Set `ActiveRecord::Journal.configuration.autorecording_enabled = false`
3. Track actions using ActiveRecord::Journal.tag or ActiveRecord::Journal.context

# Settings

## entries_class

* It is required and defaults to `nil`.
* Expects to receive a String or Class.
* This setting defines the default model in charge of persisting the tracked CRUDs. 
* If the model configuration does specify the custom_entries options, it will default to the value of this setting.

> ex: `ActiveRecord::Journal.configuration.entries_class='MyLogModel'`
 
## tags_class

* It is required and defaults to `nil`.
* Expects to receive a String or Class.
* Similar to `entries_class`, this setting defines the default model for the tags associated with the entries.
* If the model configuration does specify the tags_class options, it will default to the value of this setting.

> ex: `ActiveRecord::Journal.configuration.tags_class='MyTagModel'`

## autorecording_enabled

* It is not required and defaults to `true`.
* Expects to receive a Boolean.
* When it is true, the gem will automatically track the CRUDs of the configured models.
* When it is false, it will only track the actions defined in `ActiveRecord::Journal.tag` or `ActiveRecord::Journal.context`.

> ex: `ActiveRecord::Journal.configuration.autorecording_enabled=false`

See [recording modes](https://github.com/mkiroshdz/active_record-journal/wiki/Recording-Modes) for more information.
# Models for entries and tags

The gem delegates the user the responsibility of creating the models to persist the CRUDs data with a couple of constraints:

## Schema

The schema definition should contain some fields for the correct working of the gem:

### Entries

```ruby

create_table :my_entries_table do |t|
  # t.string :changes_map 
  t.jsonb :changes_map
  t.string :action
  t.string :journable_type
  t.integer :journable_id
  t.string :journal_tag_type
  t.integer :journal_tag_id
  t.datetime :created_at
  # Your definitions
end
```

### Tags

```ruby
create_table :my_tags_table do |t|
   t.string :journable_type
   t.integer :journable_id
   # Your definitions
end
```

## changes_map setter logic

The `#changes_map=` method in your entries models expects a hash regardless of the adapter or DB type. If the type you are using requires serialization you should handle that in your entries model.

ex: 
> Given that the DB type of changes_map is a string

```ruby
class MyEntry < ActiveRecord::Base
  serialize :changes_map, JSON
  # Your logic
end
```
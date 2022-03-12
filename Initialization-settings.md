### entries_class=(String|Class)

* It is required and defaults to `nil`
* This setting defines the default model in charge of persisting the tracked CRUDs. 
* If the model configuration does specify the custom_entries options, it will default to the value of this setting.

> ex: `ActiveRecord::Journal.configuration.entries_class='MyLogModel'`
 
### tags_class=(String|Class)

* It is required and defaults to `nil`
* Similar to `entries_class`, this setting defines the default model for the tags associated with the entries.
* If the model configuration does specify the tags_class options, it will default to the value of this setting.

> ex: `ActiveRecord::Journal.configuration.tags_class='MyTagModel'`

### autorecording_enabled=(Boolean)

* It is not required and defaults to `true`
* When it is true, the gem will automatically track the CRUDs of the configured models.
* When it is false, it will only track the actions defined in `ActiveRecord::Journal.tag` or `ActiveRecord::Journal.context`.

> ex: `ActiveRecord::Journal.configuration.autorecording_enabled=false`

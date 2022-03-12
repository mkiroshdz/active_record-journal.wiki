# Setup

In order to track the CRUDs of your model, you need to have available some methods to customize the tracking of your model.

```ruby
class ApplicationRecord < ActiveRecord::Base
  self.abstract_class = true
  extend ActiveRecord::Journal::Journable
end

class MyTrackeModel < ApplicationRecord
  journal_writes
  journal_reads
end
```

The `ActiveRecord::Journal::Journable` module will allow you to use: 

* `journal_writes` to track creates, updates, and destroys
* `journal_reads` to track reads.

# Tracking

`journal_writes` and `journal_reads` define a set of rules that are evaluated one by one when a CRUD is triggered. If the rule will create an entry will depend on the options provided.

ex:

```ruby
class Book < ApplicationRecord    
  journal_reads unless: :best_seller?
  journal_reads entries_class: CustomBookChangeLog, tag_class: BookChangeTag, if: :best_seller?
  journal_writes on: %i[create update]
  journal_writes on: %i[destroy], if: ->(record) { record.best_seller? }
end
```

# Options

## if

* Expects to receive String, Symbol, Proc, or Lambda.
* This option defines if a given instance of the tracked model should be tracked depending on the evaluated condition.
> ex: `journal_reads if: :should_log_read_journals?`
> ex: `journal_writes if: :should_log_read_journals?`

## unless

* Expects to receive String, Symbol, Proc, or Lambda.
* This option defines if a given instance of the tracked model should be tracked depending on the evaluated condition.
> ex: `journal_reads unless: :should_not_log_read_journals?`
> ex: `journal_writes unless :should_not_log_read_journals?`

## entries_class

* Expects to receive Class and defaults to `ActiveRecord::Journal.configuration.entries_class`
* This option defines the model in charge of persisting the tracked CRUDs. 

> ex: `journal_reads entries_class: MyCustomEntry`

## tags_class

* Expects to receive Class and defaults to `ActiveRecord::Journal.configuration.tags_class`
* This option defines the model in charge of persisting the tags. 

> ex: `journal_reads tag_class: MyCustomTag`

## on

* Expects to receive an array of strings or symbols.
* The allowed values are: `%i[create update destroy]`
* By defaults allows: `%i[create update destroy]`
* This option defines the type of actions that will be tracked.

> ex: `journal_writes on: %i[create]`

## only

* Expects to receive an array of strings or symbols.
* This option defines the only fields that should be tracked and discards the rest of the changes.

> ex: `journal_writes only: %i[tracked_field1, tracked_field2]`

## mask

* Expects to receive an array of strings or symbols.
* This option defines the fields we want to track without value. (ex: passwords and tokens)

> ex: `journal_writes mask: %i[tracked_field1]`

## except

* Expects to receive an array of strings or symbols.
* This option defines the fields that should be discarded when tracking changes.

> ex: `journal_writes only: %i[discarded_field1, discarded_field2]`
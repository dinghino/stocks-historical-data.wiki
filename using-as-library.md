# Using this project as a dependecy

This project is built to be usable as a dependency or as a base to create your
local sources/outputs and just use them (as long as they follow the specs).

I will refactor some things to allow for easier interfacing (i.e. no need to
manually import and use Settings).

The core elements are

* `App` that runs the main application loop
* `Settings` containing all the settings for the components and can load/save from/to file
* `manager` takes care of storing and providing the actual components.
If a component is not in the manager it is not usable.

## Manager

The manager offer various ways to register components, initialize it and override
defaults components.

The most important method of the manager is `init` that takes optional arguments:

* `objects` - list/object - a list of or an individual handler's object(s)
(see [creating new components](./creating-new-components))
* `modules` - list/object - a list of or an individual module(s)
* `skip_default` - bool - To NOT register all the default handlers
  **NOTE** this will still register the `default` csv dialect, for now at least
  If you don't want that you can clear it with `manager.clear()`

## Simple example usage

```python
from stonks import Settings, App, manager, exceptions


# Register all the components in the library
manager_ok = manager.init()
# OR register your own modules and optionally avoid default handlers with `skip_init`
# manager_ok = manager.init(
#   objects=[my_source_1, my_writer_1],
#   modules=[my_collection_2],
#   skip_default=True
# )

settings = Settings(settings_path=PATH_TO_SETTINGS_FILE)
# will load the settings from file and validate it.
# If not called, settings will be empty and you'll have to setup each property
# by hand. Validation on the value is on the setters, if required, but
# can/should also be called manually if things are changed from the file or not
# loaded.
settings_ok = settings.init()

try:
  # Change/set the start date. if not initialized this should be done with
  # all the properties
  # will also throw a custom exception in case things go wrong
  # In case of dates the format is YEAR MONTH DAY with a bunch of divider options
  settings.start_date = '2021/4/1'
  settings.end_date = '2021-5-1'
except exceptions.DateException as e:
  print(e)

# Manually validate settings
settings_ok = settings.validate()
if not settings_ok:
  for err in settings.error:
    print(err)

# app.run is a generator and will yield the result of the write for the output
# For now that returns only True/False but we may decide that it have to return
# more things in the future, like a dict or tuple with additional info.
for run in app.run():
  pass

```

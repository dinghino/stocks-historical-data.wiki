# Adding new sources and writer handlers

The way this project is setup it allows to easily set up new modules for sources
or output types and automatically add them to the application.

The main families of components are

* [Sources handling components](#sources-components)
* [Writer handling components](#writer-components)

If you feel confidend that you don't need to read this you can skip ahead and
check `stonks.components.handlers` to see some working example and figure it out
by yourself. `finra` is a nice example.

> **NOTE**: I'm planning yet again to change some stuff, especially on the `Writer`
> family of classes, so this documentation is not super in depth for now.
> I'll be updating it when I feel confident on the changes.

## Definitions

Naming is still a work in progress due to confusing names I'm currently using
- sorry! - but for now I didn't manage to come out with better names.

Components are organized in `modules` and `objects`

* handler `objects` are containers with the actual class(es) that handle either _writing_
  or _handling a source_ and all the related constants and variable
* `modules` are a collection of objects.

The main difference is that handler `objects` can be actual objects as in `type class`
or even instances, but also `python modules`, while our `modules` are actual
modules and contains various handler `objects`.

### Setting up `objects`

As you think about it, I've called them objects because they can be both python
modules as well as actual objects.

You can create either follow what's below to do it _properly_ as I intended, but
the following will work just fine too, when processing them individually in the `manager`
(see [using as a library](./using-as-library)).

```python
class my_source:
    source = "my_source"
    class Parser(ParserBase):
      # ...
    class Fetcher(FetcherBase):
      #...
```

## Sources Components

These are in charge of retrieving and parsing the data, caching it and making it
available for further processing, usually by a `Writer`.

For a source module to be valid it is required to have some properties while others
are optional:

Required attributes are:

* `Fetcher` - the **class** in charge of retrieving the data. Must inherit from `FetcherBase`
* `Parser` - the **class** in charge of parsing and caching the data. Must inherit from `ParserBase`
* `source` - unique string identifying the source _by name_. Can be anything you want
but there can be only one source with the same `source` attribute registered at one time.

> `source` MUST be the value returned by both `Fether` and `Parser` `is_for()` method
> since that is used to ensure they are correctly coupled.

Optional (but recommended) attributes are:

* `friendly_name` - string that will be shown to the user on the menus. This allows to
use whatever you want as `source`, but can also be the same.
* `description` - a string that will describe to users (and other devs!) what that
source actually is. see [formatting syntax](./formatting-syntax) to learn more

> ### :warning:
> `friendly_name` is actually required if you plan to release the component and/or
> use it on the interactive menu, since without it it will probably crash badly for now.

### Base classes
base classes can be imported from
* `stonks.components.base_fetcher` for ` FetcherBase`
* `stonks.components.base_parser` for `ParserBase`

### Standard structure

```bash
├── components/
│   ├── handlers/
│   │   ├── <source_name>
│   │   │   ├── __init__.py
│   │   │   ├── <source_name>_fetcher.py
│   │   │   ├── <source_name>_parser.py
│   │   │   └── constants.py  # define all the constants like source, description...
```

In `__init__.py` you should import at least (so they are available from there)

```python
from .<source_name>_fetcher import MyFetcher as Fetcher
from .<source_name>_parser import MyParser as Parser
from .constants import *
```

## Writer Components

These are in charge of actually writing the data somewhere, being a file, a database
or wherever you may think of. They ideally take and know the data from the `Parsers`
and process them as they like.

For now, since the settings are generalized and only allow to write to file that's
the only available option, but if you want/need you can setup other writers for other
file types besides `csv`.

Similar to the [Source Components](#source-components) They have both required and
optional attributes that they may have. Where they differ is that:

* Instead of having `Parser` and `Fetcher`, writers are supposed to expose a `Writer`
class
* Instead of `source` they have to have `output_type`. The requirements are the same.

### Base classes
base classes can be imported from
* `stonks.components.base_writer` for `WriterBase`

### Standard structure
```bash
├── components/
│   ├── writers/
│   │   ├── <output_type_name>
│   │   │   ├── __init__.py
│   │   │   ├── <output_type>_writer.py
│   │   │   └── constants.py  # define all the constants like source, description...
```

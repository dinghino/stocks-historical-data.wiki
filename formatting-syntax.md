# Custom formatting syntax

When you setup your `description` for the components you can use a special syntax
to highlight words. On the backend this is done through [termcolor](https://pypi.org/project/termcolor/)
so you can reffer to their documentation for the available syntax for **colors** and **styling**

The formatting syntax is currently done by extending `string.Formatter`;
instead of replacing the `{key}` it will use the arguments provided to format it.

```python
description="this is your description {title:red} in red"
description="this is your description {title:bold} bold"
description="this is your description {title:red|bold} red AND bold"
```

The format as you can see is `{word:[ color/style ][ |style ]}`

If only the first one is provided it will be automatically detected if it's a color
or a style, otherwise the first has to be a color and the second a style.

# :warning: String content
Since we actually override in the end `string.format` we have a few minor issues.

Specifically you **cannot use** the `.` and `:` characters inside your string to format,
since they are used as our delimiter or for the default formatting (to format numbers)
So it can cause major issues.

> As a rule of thumb, if you write your description and when testing the cli the page doesn't
> load, it means that there's probably something wrong with the text there.

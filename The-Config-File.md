Gerdr uses a JSON config file to tell it what it should do. This config will define which HTML elements/attributes to seek and what to do with them. The easiest way to understand the config file is to show two examples.

In this example Gerdr will remove the `href` attribute on each `a` element found in the DOM:

```JSON
{
    "elements": {
        "a": {
            "action": "remove",
            "attributes": ["href"]
        }
    }
}
``` 
In this other example Gerdr will remove any `a` elements found.

```JSON
{
    "elements": {
        "a": {
            "action": "remove"
        }
    }
}
```

Inside the file Gerdr looks for an object called `elements` which, in turn should have each HTML element as an object having a `action` attribute and optionally an `attributes` array. If the `attributes` array is present, the action will be performed on them. If not the action will be performed on the entire elements.
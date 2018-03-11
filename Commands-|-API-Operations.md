Each API operation defined in the specification is given its own distinct command in the CLI. The `operationId` property value is used as the name of the command.

## Operation Grouping

If the `operations.groupBy` option is set to something other than `none`, the operations are grouped as follows:

Example spec:

```javascript
{
  ...
  "paths": {
    "/widget": {
      "post": {
        "operationId": "addWidget",
        "tags": ["admin"]
        ...
      },
      "get": {
        "operationId": "getWidgets",
        "tags": ["reporting"]
        ...
      }
    },
    "/whizbang": {
      "update": {
        "operationId": "updateWhizbang",
        "tags": ["admin"]
      }
    }
  }
  ...
}
```

| `operations.groupBy` | Generated Commands                                                            |
| :------------------- | :---------------------------------------------------------------------------- |
| `none`               | `add-widget`<br />`get-widgets`<br />`update-whizbang`                        |
| `path`               | `widget add-widget`<br />`widget get-widgets`<br />`whizbang update-whizbang` |
| `tag`                | `admin add-widget`<br />`admin update-whizbang`<br />`widget get-widgets`     |

When operations are grouped, you can type `help <group-name>` to get a listing of all commands in that group.

Also, grouped operations will have an alias of their operation ID so that they can be invoked without having to specify the group name as well. In the example below, either command line will invoke the same command:

```
swagger-petstore$ pet get-pet-by-id 1
```

```
swagger-petstore$ get-pet-by-id 1
```


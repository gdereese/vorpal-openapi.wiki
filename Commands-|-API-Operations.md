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

## Parameters

Each parameter defined in the operation's `parameters` object is mapped to an operation parameter in the CLI. They are handled as they are defined in the spec; parameters where `required = true` are required for the command to be executed, all others are optional.

If a body parameter is defined for the operation, it is possible to read the contents of a file directly the request body by specifying the path to the file prepended with the string `file@`:

```
swagger-petstore$ pet add-pet file@path/to/file
```

## Options

Each API operation command has the following options to configure additional aspects of the request made by the command:

| Option                    | Description                                                                                                                                                           |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--request-content-type`  | Indicates the content type of the request body. Available options are taken from those listed in the operation spec's `consumes` object.                              |
| `--response-content-type` | Indicates the desired content type of the response to be returned. Available options are taken from those listed in the operation spec's `produces` object.           |
| `--to-file`               | Writes the operation's response body to a file. This option is only available if the operation specifies one or more response content types in the `produces` object. |
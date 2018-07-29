Custom [Macro](https://github.com/thedevsaddam/gojsonq/wiki/Queries#macrooperator-queryfunc) function can be used to solve various probelm. Here is an example to solve probelm like: `SELECT * FROM data WHERE fid = 10 AND COUNT(SELECT * FROM children) = 3`

```go
package main

import (
	"fmt"

	"github.com/davecgh/go-spew/spew"
	"github.com/thedevsaddam/gojsonq"
)

const json = `{
  "data":[
    {
      "fid":10,
      "children":[
        {
          "cid":121
        },
        {
          "cid":122
        },
        {
          "cid":125
        }
      ]
    },
    {
      "fid":10,
      "children":[
        {
          "cid":123
        },
        {
          "cid":124
        }
      ]
    }
  ]
}`

func main() {

	var count = func(x, y interface{}) (bool, error) {
		yv, ok := y.(int)
		if !ok {
			return false, fmt.Errorf("%v is must be an integer", y)
		}

		xv, ok := x.([]interface{}) // do various check for yourself
		if !ok {
			return false, fmt.Errorf("%v must be an array", x)
		}

		if len(xv) == yv {
			return true, nil
		}

		return false, nil
	}
	q := gojsonq.New().Macro("count", count).JSONString(json).From("data").
		Where("fid", "=", 10).Where("children", "count", 3)
	spew.Dump(q.Get(), q.Error())
}

```

[Reference](https://github.com/thedevsaddam/gojsonq/issues/22)
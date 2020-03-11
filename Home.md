# What is GoJSONQ

GoJSONQ provides [simple](https://github.com/thedevsaddam/gojsonq/wiki/Queries#jsonstringjson), [elegant](https://github.com/thedevsaddam/gojsonq/wiki/Queries#selectproperties) and [fast](https://github.com/thedevsaddam/gojsonq/wiki/Benchmark) [ODM](https://github.com/thedevsaddam/gojsonq/wiki/Queries#frompath) like API to access/query JSON, [YAML, XML, CSV](https://github.com/thedevsaddam/gojsonq/wiki/How-to-use-YAML,-XML,-CSV%3F) data.

Let's have a first look:

```go
package main

import (
	"fmt"

	gojsonq "github.com/thedevsaddam/gojsonq/v2"
)

func main() {
	const jsonStr = `{"movies":[{"name":"Pirates of the Caribbean","sequels":[{"name":"The Curse of the Black Pearl","released":2003},{"name":"Dead Men Tell No Tales","released":2017}]}]}`
	jq := gojsonq.New().JSONString(jsonStr)

	name := jq.Find("movies.[0].name")
	fmt.Println("name: ", name) // name:  Pirates of the Caribbean

	fsequel := jq.Reset().Find("movies.[0].sequels.[0].name")
	fmt.Println("first sequel: ", fsequel) // first sequel:  The Curse of the Black Pearl
}

```

Deeply nested JSON property can be grabbed easily!

***Let's find more API details in [Queries page](https://github.com/thedevsaddam/gojsonq/wiki/Queries)***
## YAML
You can use YAML data to query using this package as it a strict superset of JSON. The `SetDecoder` option can be used to obtain this.

<details><summary>Sample data (data.yaml)</summary>
<pre>
invoice: 34843
date: 2001-01-23T00:00:00.000Z
bill-to:
    given: Chris
    family: Dumars
    address:
        lines: "458 Walkman Dr.\nSuite #292\n"
        city: 'Royal Oak'
        state: MI
        postal: 48046
ship-to:
    given: Chris
    family: Dumars
    address:
        lines: "458 Walkman Dr.\nSuite #292\n"
        city: 'Royal Oak'
        state: MI
        postal: 48046
product:
    -
        sku: BL394D
        quantity: 4
        description: Basketball
        price: 450
    -
        sku: BL4438H
        quantity: 1
        description: 'Super Hoop'
        price: 2392
tax: 251.42
total: 4443.52
comments: "Late afternoon is best. Backup contact is Nancy Billsmer @ 338-4338.\n"

</pre>
</details>

Let see an example:

```go
package main

import (
	"encoding/json"
	"fmt"

	y "github.com/ghodss/yaml"
	"github.com/thedevsaddam/gojsonq"
)

func main() {

	jq := gojsonq.New(gojsonq.SetDecoder(&yamlDecoder{})).File("./data.yaml")
	jq.From("product").Where("price", "<=", 500)
	fmt.Printf("%#v\n", jq.First())
}

type yamlDecoder struct {
}

func (i *yamlDecoder) Decode(data []byte, v interface{}) error {
	bb, err := y.YAMLToJSON(data)
	if err != nil {
		return err
	}
	return json.Unmarshal(bb, &v)
}

```
By default `gojsonq` use JSON data for query, you may use [YAML](#yaml), [XML](#xml) data too.

## YAML
You can use YAML data to query using this package as it's a strict superset of JSON. The `SetDecoder` option can be used to obtain this.

<details><summary>Sample data (data.yaml). [Data source: https://yaml.org/start.html]</summary>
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


## XML
The `SetDecoder` option can be used to obtain query XML data using the package like YAML.

<details><summary>Sample data (data.xml). [Data source: https://www.w3schools.com/xml/]</summary>
<pre>

<?xml version="1.0" encoding="UTF-8"?>
<breakfast_menu>
<food>
    <name>Belgian Waffles</name>
    <price>$5.95</price>
    <description>
   Two of our famous Belgian Waffles with plenty of real maple syrup
   </description>
    <calories>650</calories>
</food>
<food>
    <name>Strawberry Belgian Waffles</name>
    <price>$7.95</price>
    <description>
    Light Belgian waffles covered with strawberries and whipped cream
    </description>
    <calories>900</calories>
</food>
<food>
    <name>Berry-Berry Belgian Waffles</name>
    <price>$8.95</price>
    <description>
    Belgian waffles covered with assorted fresh berries and whipped cream
    </description>
    <calories>900</calories>
</food>
<food>
    <name>French Toast</name>
    <price>$4.50</price>
    <description>
    Thick slices made from our homemade sourdough bread
    </description>
    <calories>600</calories>
</food>
<food>
    <name>Homestyle Breakfast</name>
    <price>$6.95</price>
    <description>
    Two eggs, bacon or sausage, toast, and our ever-popular hash browns
    </description>
    <calories>950</calories>
</food>
</breakfast_menu>

</pre>
</details>

See the example below:

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"

	xj "github.com/basgys/goxml2json"
	"github.com/thedevsaddam/gojsonq"
)

func main() {

	jq := gojsonq.New(gojsonq.SetDecoder(&xmlDecoder{})).File("./data.xml")
	jq.From("breakfast_menu.food").Where("calories", "=", "600")
	fmt.Printf("%#v\n", jq.Get())
}

type xmlDecoder struct {
}

func (i *xmlDecoder) Decode(data []byte, v interface{}) error {
	buf, err := xj.Convert(bytes.NewReader(data))
	if err != nil {
		return err
	}
	return json.Unmarshal(buf.Bytes(), &v)
}

```
# hoarddb-bson

A Go library implementing BSON as specified at bsonspec.org.

It encodes Go values to BSON, decodes BSON to Go values, and reads fields straight from the bytes. The hoardDB server and its Go driver use it.

- Package `bson`, module `github.com/hoarddb/hoarddb-bson`.
- Needs Go 1.23 or later. No dependencies.
- Tagged `v0.x` while the API settles: the API can still change.
- Licensed under Apache-2.0. See `LICENSE`; origin notices are in `NOTICE` and `THIRD-PARTY-NOTICES`.

## Install

```bash
go get github.com/hoarddb/hoarddb-bson
```

## Example

Save this as `main.go` in a module and run `go mod tidy && go run .`:

```go
package main

import (
	"fmt"
	"log"

	"github.com/hoarddb/hoarddb-bson/bson"
)

type User struct {
	Name string `bson:"name"`
	Age  int32  `bson:"age"`
}

func main() {
	raw, err := bson.Marshal(bson.D{{Key: "name", Value: "Ada"}, {Key: "age", Value: int32(36)}})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(bson.Raw(raw).Lookup("name").StringValue())

	var user User
	if err := bson.Unmarshal(raw, &user); err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", user)
}
```

It prints:

```text
Ada
{Name:Ada Age:36}
```

## What it does

- **Encode and decode:** `Marshal` and `Unmarshal` work on structs (with `bson` tags), maps, `bson.D` (an ordered document) and `bson.M` (a map).
- **Read without decoding:** `bson.Raw` is the bytes of one document. `Lookup` finds a field, nested fields included (`Lookup("address", "city")`), without decoding the rest.
- **Check bytes from outside:** `bson.Validate(raw, bson.Limits{Depth: 100})` checks the lengths, terminators, types and nesting depth in one pass, without copying, and returns a `bson.Document`. A refusal says what is wrong and where. `Validate` does not check UTF-8.
  - `Limits.Depth` is required, from 1 to `MaxNestingCeiling`. There is no default.
  - `Limits.Size` caps the document's bytes; 0 means no cap.

`docs/api-inventory.md` lists every exported name.

## Testing

```bash
go test ./...
bash scripts/check-synced.sh
```

`scripts/check-synced.sh` checks that the files in `testdata/vectors/` match their `SHA256SUMS`.

## Contributing

Pull requests to the code are welcome. `testdata/vectors/` is copied from the hoardDB server and is not edited here. If a vector looks wrong, open an issue that says what you read and what you saw.

## Licence

Apache-2.0. See `LICENSE`.

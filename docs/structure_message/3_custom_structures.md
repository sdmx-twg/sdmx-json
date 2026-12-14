# Custom Structure Instances

A Custom Structure Definition (CSD) lets an agency define a brand new kind of
maintainable artefact that does not exist in the SDMX Information Model — a
pivot table layout, a glossary, a report template. Because the shape of those
artefacts is invented by the agency rather than fixed by SDMX, the official
SDMX-JSON structure schema cannot describe them.

What the official schema does describe is the *definition* itself
(`data/customStructureDefinitions`, validated by `CustomStructureDefinitionType`)
and the parts of an *instance* that every SDMX artefact has
(`data/customStructures`, where the instances are grouped in one array per class
and validated by `CustomStructureInstanceType`): `id`,
`agencyID`, `version`, `name`, `links`, and the
`customStructureDefinition` field that says which definition the instance
follows, which is mandatory unless the instance is a stub. `CustomStructureInstanceType` is deliberately **open** — it does not set
`unevaluatedProperties: false` — so the agency's own fields are allowed through
without being checked.

Everything else has to come from a second schema, **derived from the CSD**. Given
a definition that declares a `dataflow` property and a repeating `rows` property,
you can work out mechanically that instances must carry a `dataflow` field
holding a dataflow URN — unless the instance is a stub — and may carry a `rows`
array. That derived schema is what
the `*-schema.json` files in this folder are. They are not part of the SDMX
distribution and never will be: there is one per CSD version, they are produced by
software from the CSD, and they are only meaningful to systems that know about
that particular CSD.

This gives a two-level validation model, which is intentional:

| Validating with | Checks |
| --- | --- |
| The official structure schema alone | The message, the definitions in full, and the standard maintainable parts of each instance. Custom content passes untouched. |
| The official schema **plus** the derived schemas | The above, and the custom content of every instance whose definition you hold. |

An instance of a CSD you have never seen is therefore never rejected — it is
simply not checked in depth, and the dangling reference is caught later by
referential integrity checking. This mirrors the `processContents="lax"` wildcard
used by SDMX-ML for the same purpose.

# Generating Schema for Custom Instances

The rules below turn one CSD into one JSON Schema. They are deterministic: two
implementations following them produce equivalent schemas.

Throughout, `<structure-schema>` stands for
`https://json.sdmx.org/2.2/sdmx-json-structure-schema.json`. Every example is
taken from the files in the samples folder for custom structure definitions: the running example builds up
`pivot_table_1.0.0-schema.json` from `pivot_table_csd.json`, piece by piece, and
where the pivot table does not exercise a rule the glossary
(`custom_item_scheme_csd.json` → `glossary_1.0.0-schema.json`) is used instead.
Long descriptions are trimmed from the fragments to keep them readable.

## 1. What the generated schema validates

Generate **one schema per version of each non-abstract CSD**, and have it
validate **one instance object** — a single member of one of the arrays in the
message's `data/customStructures` object — not a whole message. A CSD which sets
`isAbstract` to `true` has no instances, so no schema is generated for it; its
content reaches a schema only through the definitions which extend it (see
*Abstract definitions and extension* in section 2). Combining the instance schemas into a message-level schema is a
separate step, covered in the next section.

```json
{
    "$id": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0)",
    "$schema": "https://json-schema.org/draft/2019-09/schema",
    "description": "Dynamically generated schema for urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0) …",
    "$ref": "#/$defs/PivotTable",
    "$defs": {
        "PivotTable":       { "…": "the CSD itself, named by its sdmxClassName, section 2" },
        "RowColType":       { "…": "a customType, named by its id, section 3" },
        "SliceType":        { "…": "a customType, named by its id, section 3" },
        "AbstractRowColType": { "…": "a base definition, used by RowColType and SliceType, section 4" }
    }
}
```

**$id**  - a stable *$id* property is required so it can be referenced by the wrapper schema. 
A URL resolving to the published location of the schema can be used. If the schema is not
published, the URN of the CSD that the schema is generated for should be used.

**$schema** - fixed value `https://json-schema.org/draft/2019-09/schema`

**description** - optional description

**$ref** - `#/$defs/<SdmxClassName>`, using the `sdmxClassName` defined in the CSD

**$defs** - one entry per Custom Type defined in the CSD or inherited by it, one additional entry for
the SdmxClassName defined in the CSD, and one `Abstract` entry for each Custom Type
which is extended by another (see section 4).

`AbstractRowColType` is the one name in that list which does not come from the CSD. 
It is generated because SliceType extends RowColType, an `Abstract[custom type]` is required
to provide the base properties which both SliceType and RowColType share. Derive the
name predictably — `Abstract` prefixed to the Custom Type's `id` — and check it does not
collide with a Custom Type `id` in the CSD, since those are the names a modeller controls.

## 2. The Root Type

```json
"PivotTable": {
    "type": "object",
    "allOf": [
        { "$ref": "<structure-schema>#/$defs/CustomStructureInstanceType" },
        { "$ref": "<structure-schema>#/$defs/specificationExtensions" },
        {
            "properties": {
                "customStructureDefinition": {
                    "const": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0)"
                },
                "dataflow": { "$ref": "<structure-schema>#/$defs/DataflowReferenceType" },
                "rows":     { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/RowColType" } },
                "cols":     { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/RowColType" } },
                "slice":    { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/SliceType" } }
            },
            "if":   { "properties": { "isExternalReference": { "const": true } }, "required": ["isExternalReference"] },
            "else": { "required": ["dataflow"] }
        }
    ],
    "unevaluatedProperties": false
}
```

The root type is the SdmxClassName of the CSD, with the following properties:

**type** - fixed value `object`

**allOf** - array of three entries

1. `{"$ref": "<structure-schema>#/$defs/CustomStructureInstanceType"}` - brings in
   `id`, `agencyID`, `version`, `name`/`names`, `description`/`descriptions`,
   `links`, `annotations`, `isPartial` and `customStructureDefinition`.
2. `{"$ref": "<structure-schema>#/$defs/specificationExtensions"}` - allows `x-`
   extension fields.
3. A branch declaring the CSD's properties — those it inherits, when its `base`
   is another definition (see below), and its own — following the rules in
   section 5.

**unevaluatedProperties**  fixed value `false`

As the root type is also a custom type, the rules in section 5 apply to the `properties` section. In addition
this section declares the `customStructureDefinition` property, fixed by a `const` to the URN of the CSD which this
schema is generated for.

### Stubs

An instance may be returned as a stub. A stub is an instance with
`isExternalReference` set to `true`: like the stub of any other maintainable
artefact, it carries only the maintainable properties (`id`, `agencyID`,
`version`, `name`, and the `structureURL` where the full instance can be
retrieved), and none of the content which its definition declares — not even
the reference to the definition. A stub of the pivot table above is just:

```json
{
    "id": "POP_SEX_AGE", "agencyID": "OECD", "version": "1.0.0",
    "name": "Population by Sex and Age",
    "isExternalReference": true,
    "structureURL": "https://registry.example.org/sdmx/v2/structure/custom.imf.PivotTable/OECD/POP_SEX_AGE/1.0.0"
}
```

So the mandatory properties of the definition are required only of a full
instance. The root type therefore does not put its `required` list directly on
the branch which declares the properties; it wraps it in an `if`/`else` on
`isExternalReference`:

```json
"if":   { "properties": { "isExternalReference": { "const": true } }, "required": ["isExternalReference"] },
"else": { "required": ["dataflow"] }
```

The `else` holds what would otherwise be the `required` list, built by the rules
of section 5a. When that list is empty — as for the glossary and the dashboard,
whose properties are all optional — generate neither the `if` nor the `else`.
`isExternalReference` defaults to `false`, so an instance which omits it is a
full instance, and `"required": ["isExternalReference"]` inside the `if` stops
it from matching vacuously. `CustomStructureInstanceType` applies the same
condition to `customStructureDefinition`, so the official schema alone accepts a
stub with no reference to its definition.

The rule applies only to the root type. The properties of a custom type keep
their `required` list as it stands, because a stub never contains a custom type
object. The `const` of `customStructureDefinition` and the type of every
property apply whenever the property is present, in a stub as in a full
instance, and so do the mutually exclusive sets (section 5c), which only forbid
properties. A generated schema does not forbid a stub from carrying content: as
in SDMX-ML, what a stub omits is left to its sender.

Unlike XML Schema 1.0, which cannot make an element mandatory only when an
attribute has a given value, and so makes every immediate child of the instance
optional in the generated XSD, JSON Schema can express the condition, so a full
instance which omits a mandatory property is still rejected by the generated
schema.

### Abstract definitions and extension

A CSD may set `isAbstract` to `true`. An abstract definition cannot have
instances; it exists to be extended by other definitions, which reference it by
URN in their `base` field, in place of `Maintainable` or `ItemScheme`, and
inherit its properties, mutually exclusive sets and custom types. The pair in
the samples is `visualisation_csd.json`, which is abstract, and
`chart_csd.json`, which extends it:

```json
{
    "id": "VISUALISATION", "version": "1.0.0", "agencyID": "IMF",
    "sdmxClassName": "Visualisation",
    "isAbstract": true,
    "properties": [
        { "id": "dataflow", "maxOccurs": 1, "reference": ["Dataflow"] },
        { "id": "axes", "minOccurs": 0, "customType": "AxisType" }
    ],
    "customTypes": [
        { "id": "AxisType", "extends": "Identifiable", "sdmxClassName": "Axis", "properties": [ "…" ] }
    ]
}
```
```json
{
    "id": "CHART", "version": "1.0.0", "agencyID": "IMF",
    "sdmxClassName": "Chart",
    "base": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:VISUALISATION(1.0.0)",
    "properties": [
        { "id": "chartType", "maxOccurs": 1, "format": { "dataType": "String", "pattern": "(bar|line|pie|scatter)" } },
        { "id": "measure", "maxOccurs": 1, "indirectReference": { "targetClass": "Measure", "context": "dataflow" } },
        { "id": "series", "minOccurs": 0, "customType": "SeriesType" }
    ],
    "customTypes": [
        { "id": "SeriesType", "extendsType": "AxisType", "sdmxClassName": "Series", "properties": [ "…" ] }
    ]
}
```

The rules the definitions themselves must follow are:

- **A definition is semantically versioned.** The `version` of a CSD is
  mandatory and must be a semantic version (`1.0.0`, or `1.0.0-draft`); the
  legacy two part format (`1.0`) is rejected by the standard schema, in the
  `version` field and in a `base` reference. A legacy version
  is fully mutable, and a definition is a class on which its instances, their
  generated schema and the definitions extending it all depend, so it has to be
  able to promise that a version does not change. The instances are not
  restricted: a custom structure instance is ordinary metadata and may use a
  two part or a three part version.
- **Only an abstract definition may be a base**, and a definition has one base.
  The extending definition may itself be abstract, so chains can be of any
  depth, but they must be acyclic. A non-abstract definition is therefore always
  a leaf, and the class in an instance URN identifies exactly one definition.
- **Every chain ends at an SDMx base type.** Following the `base` references
  upwards always arrives at a definition whose `base` is `Maintainable` (stated
  or by default) or `ItemScheme`, and that is the SDMx base type of every
  definition in the chain. It is what selects `custom` or `customscheme` as the
  root package token of the instance URN. When it is `ItemScheme`, an abstract
  definition may leave the `items` property for the extending definitions to
  declare — which lets each of them give its items a different type — but every
  non-abstract definition must end up with one, declared or inherited.
- **An abstract definition still has an `sdmxClassName`.** No instance URN
  carries it, but it identifies the definition together with everything that
  extends it, so a system can work at the abstract level — retrieve every
  `custom.imf.Visualisation` maintained by an agency, say, and get back charts
  and any other kind of visualisation. It is also a valid reference target (see
  section 5b).
- **Inherited custom types need no special treatment for their URNs.** The URN
  class of a nested object is always the class name of the definition of the
  instance followed by the class name of its custom type (section 6), so an
  axis is a `custom.imf.ChartAxis` in a chart and would be a
  `custom.imf.MapAxis` in a map, although `AxisType` is declared only once.
- **Extension is additive only**, as it is for custom types. An extending
  definition must not declare a property or custom type whose identifier it
  inherits, and its `mutuallyExclusive` sets may only name properties which it
  declares itself. It may use what it inherits: `SeriesType` extends the
  inherited `AxisType`, and `measure` takes the inherited `dataflow` property as
  the context of its indirect reference.
- **The reference is to an explicit version.** `base` accepts the URN of one
  version of the abstract definition (`1.0.0`) and not a wildcarded, late bound
  one (`1.0+.0`). Late binding exists so that metadata can evolve — a new code
  in a codelist — without touching what references it, but an abstract
  definition is not that kind of content: it is part of the class which the
  extending definition describes. That class must not change unless the version
  of the extending definition changes, so taking up a new version of a base
  always means issuing a new version of every definition which extends it.

To generate the schema of an extending definition, **flatten the chain**:
resolve each `base` reference in turn, start from the definition at the top of
the chain, work down to the definition being generated, and treat the
properties, mutually exclusive sets and custom types collected along the way as
if that definition had declared them all itself. Everything else — the `$id`,
the name of the root type and the `const` of `customStructureDefinition` — is
taken from the definition being generated, never from one it extends:

```json
"Chart": {
    "type": "object",
    "allOf": [
        { "$ref": "<structure-schema>#/$defs/CustomStructureInstanceType" },
        { "$ref": "<structure-schema>#/$defs/specificationExtensions" },
        {
            "properties": {
                "customStructureDefinition": {
                    "const": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:CHART(1.0.0)"
                },
                "dataflow":  { "$ref": "<structure-schema>#/$defs/DataflowReferenceType" },
                "axes":      { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/AxisType" } },
                "chartType": { "type": "string", "pattern": "^(bar|line|pie|scatter)$" },
                "measure":   { "$ref": "<structure-schema>#/$defs/idType" },
                "series":    { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/SeriesType" } }
            },
            "if":   { "properties": { "isExternalReference": { "const": true } }, "required": ["isExternalReference"] },
            "else": { "required": ["dataflow", "chartType", "measure"] }
        }
    ],
    "unevaluatedProperties": false
}
```

`dataflow` and `axes` are inherited; nothing in the generated type distinguishes
them from the properties `CHART` declares. The inherited custom types are
generated into the same schema by the rules of sections 3 and 4, so
`chart_1.0.0-schema.json` defines `AxisType` and — because `SeriesType` extends
it — `AbstractAxisType` alongside `SeriesType`, and is complete without any
schema for `VISUALISATION`. The root type is deliberately flattened rather than
built from a shared definition for the abstract CSD: one generated schema then
depends on no other, and the wrapper needs nothing for a definition which has
no instances. Note that the `Abstract` prefix of section 4 is a device for
sharing the properties of an extended custom type and has nothing to do with
`isAbstract`.

Flattening means a generator must be able to resolve the whole chain. A
definition whose chain cannot be resolved cannot have a schema generated, and
its instances are treated like those of any unknown definition. Because every
reference in the chain names an explicit version, the schema remains a function
of the definition alone: one version of a definition always resolves to the same
chain and always generates the same schema.

The official structure schema checks that `base` is an SDMx base type or the URN
of an explicit version of a custom structure definition. That the definition
exists and is abstract, and the other rules listed above, are left to the
system.


## 3. Custom Types

```json
"RowColType": {
    "type": "object",
    "allOf": [
        { "$ref": "<structure-schema>#/$defs/NameableType" },
        { "$ref": "<structure-schema>#/$defs/specificationExtensions" },
        { "$ref": "#/$defs/AbstractRowColType" }
    ],
    "required": ["id"],
    "unevaluatedProperties": false
}
```

A custom type has the following properties:

**type** - fixed value `object`

**allOf** - array with the following entries

1. `{"$ref": "<base-ref>"}` — bring in properties from the base type, see the `base-ref` table for the valid replacement options.
2. `{"$ref": "<structure-schema>#/$defs/specificationExtensions"}` — allows `x-` extension fields.
3. `{"$ref": "#/$defs/Abstract<CustomType>"}` for each Custom Type this one extends, see the rules in section 4.
4. The Custom Type's own properties, following the rules in section 5. These go in an
   `{"$ref": "#/$defs/Abstract<ThisCustomType>"}` when another Custom Type extends this
   one, and in an inline branch otherwise.

Entry 3 is absent unless the Custom Type extends another, and entry 4 is a `$ref`
rather than an inline branch when the Custom Type is itself extended, so the array
usually holds three entries rather than four. `RowColType` above is base +
extensions + `AbstractRowColType`, because `SliceType` extends it and so it keeps
its own properties in the abstract type; `SliceType` in section 4 is base +
extensions + `AbstractRowColType` + an inline branch for `position`; and `TermType`
below, which neither extends nor is extended, is base + extensions + an inline
branch.

**unevaluatedProperties**  fixed value `false`

Replace `<base-ref>` with a `$ref` value from the table below, based on the Custom Type's `extends` type.

   | `extends` | `$ref` | Also add |
   | --- | --- | --- |
   | `Annotatable` (or absent, with no `sdmxClassName`) | `<structure-schema>#/$defs/AnnotableType` | — |
   | `Identifiable` (or absent, with an `sdmxClassName`) | `<structure-schema>#/$defs/IdentifiableType` | `"required": ["id"]` |
   | `Nameable` | `<structure-schema>#/$defs/NameableType` | `"required": ["id"]` |


### Recursion

A custom type may reference itself or its container. `$ref` handles this
naturally; just make sure your generator does not try to inline types and loop
forever. The glossary's `TermType` declares a `children` property whose
representation is `TermType`, which becomes:

```json
"TermType": {
    "type": "object",
    "allOf": [
        { "$ref": "<structure-schema>#/$defs/NameableType" },
        { "$ref": "<structure-schema>#/$defs/specificationExtensions" },
        {
            "properties": {
                "definition": { "type": "array", "minItems": 1,
                                "items": { "$ref": "<structure-schema>#/$defs/LocalisedValueType" } },
                "children":   { "type": "array", "minItems": 1,
                                "items": { "$ref": "#/$defs/TermType" } }
            },
            "required": ["definition"]
        }
    ],
    "required": ["id"],
    "unevaluatedProperties": false
}
```

## 4. Abstract base types

```json
"AbstractRowColType": {
    "type": "object",
    "properties": {
        "level":       { "type": "string", "pattern": "^(0|[1-9][0-9]*)$" },
        "dimension":   { "$ref": "<structure-schema>#/$defs/idType" },
        "headingText": { "type": "string" },
        "headingCode": { "$ref": "<structure-schema>#/$defs/CodeReferenceType" }
    },
    "not": { "required": ["headingText", "headingCode"] },
    "required": ["dimension"]
}
```


```json
"SliceType": {
    "type": "object",
    "allOf": [
        { "$ref": "<structure-schema>#/$defs/NameableType" },
        { "$ref": "<structure-schema>#/$defs/specificationExtensions" },
        { "$ref": "#/$defs/AbstractRowColType" },
        { "properties": { "position": { "type": "string", "pattern": "^(0|[1-9][0-9]*)$" } } }
    ],
    "required": ["id"],
    "unevaluatedProperties": false
}
```

When a custom type has an `extendsType` to extend a sibling, both types share the same base properties 
(those defined in the extended type).  These shared properties are captured in a shared  `Abstract[CustomType]`.
Both the Custom Type and extending Custom Type references this object as a `$ref` in the `allOf` array.

Note that `SliceType` repeats the base (`NameableType`) rather than referencing
`RowColType`. Do **not** `$ref` the parent *type* from the subtype: the parent
closes itself with `unevaluatedProperties: false` and would reject `position`.

## 5. Properties

Each declared property becomes one field. The field name is the property `id`.

### 5a. Cardinality decides array or single value

- **`maxOccurs` absent means unbounded**, not 1. A single-valued property must
  state `"maxOccurs": 1` explicitly.
- **`minOccurs` absent means 1**, i.e. mandatory.

From those two:

| Definition says | Instance reports | Generate |
| --- | --- | --- |
| `maxOccurs: 1` | the value directly | the value schema itself |
| anything else | an array of values | `{"type": "array", "items": <value schema>}` |

For the array case, set `minItems` to `minOccurs` when that is 2 or more, and to
`1` otherwise — an empty array is never a meaningful way to report "no values";
omit the field instead. Set `maxItems` to `maxOccurs` when it is stated. Finally,
if `minOccurs` is 1 or more, add the field to the containing object's `required`
list, in both the array and the single-value case. For the properties of the
root type that list is placed in the `else` of the stub condition (section 2),
so that it applies only to a full instance.

A property that belongs to a `mutuallyExclusive` set is effectively optional
whatever its `minOccurs` says, because at most one member of the set may appear.
Leave those out of `required`.

**Example.** Three properties from the samples, and the instance each one
produces:

| Definition | Reads as | Generated | In the instance |
| --- | --- | --- | --- |
| `{"id": "dataflow", "maxOccurs": 1}` | 1..1 | value schema, in `required` | `"dataflow": "urn:…"` |
| `{"id": "rows", "minOccurs": 0}` | 0..unbounded | array, `minItems: 1`, not required | `"rows": [ { … } ]` |
| `{"id": "definition"}` | 1..unbounded | array, `minItems: 1`, in `required` | `"definition": [ { … } ]` |

```json
"dataflow":   { "$ref": "<structure-schema>#/$defs/DataflowReferenceType" },
"rows":       { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/RowColType" } },
"definition": { "type": "array", "minItems": 1, "items": { "$ref": "<structure-schema>#/$defs/LocalisedValueType" } }
```

with `"required": ["dataflow"]` on the pivot table, in the `else` of its stub
condition, and `"required": ["definition"]` on the term.

### 5b. Representation decides the value schema

A property carries at most one representation. In the examples below, "value
schema" means the schema you then wrap — or not — according to rule 5a.

**No representation** → `{"type": "string"}`. A value property with no restriction
on its data type or facets is described by its id and cardinality alone:

```json
{ "id": "note", "minOccurs": 0, "maxOccurs": 1 }
```
```json
"note": { "type": "string" }
```

**`format`** → a value in its *lexical* form, so still `{"type": "string"}`, with
the facets translated:

| Facet | Generate |
| --- | --- |
| `minLength` / `maxLength` | `minLength` / `maxLength` |
| `pattern` | `pattern` (anchored with `^` and `$`) |
| `dataType`, `minValue`, `maxValue`, `decimals` | a `pattern` matching the lexical form and range |

Because values are strings, numeric bounds cannot use JSON Schema's `minimum`:

```json
{ "id": "level", "minOccurs": 0, "maxOccurs": 1, "format": { "dataType": "Integer", "minValue": 0 } }
```
```json
"level": { "type": "string", "pattern": "^(0|[1-9][0-9]*)$" }
```

If a range is awkward to express as a regular expression, generate the looser
pattern and leave the exact bound to the system's own validation — schema
validation is not expected to catch everything.

**`format` with `isMultiLingual: true`** → each value is a `LocalisedValueType`,
an object with `locale` and `value`. Such a property is normally left unbounded so
it can carry one value per language, in which case rule 5a makes it an array:

```json
{ "id": "definition", "format": { "dataType": "String", "isMultiLingual": true } }
```
```json
"definition": {
    "type": "array",
    "minItems": 1,
    "items": { "$ref": "<structure-schema>#/$defs/LocalisedValueType" }
}
```

which matches instance content of:

```json
"definition": [
    { "locale": "en", "value": "The total monetary value of all final goods and services …" },
    { "locale": "fr", "value": "La valeur monétaire totale de tous les biens et services finaux …" }
]
```

Note this is *not* the `name`/`names` convention used by the standard SDMX
artefacts: because a multilingual property may itself repeat, the language travels
with each value.

**`customType`** → a `$ref` to the type you generated for it in section 3:

```json
{ "id": "rows", "minOccurs": 0, "customType": "RowColType" }
```
```json
"rows": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/RowColType" } }
```

**`reference`** → the value is the URN of the referenced artefact. Pick the
tightest type in the structure schema:

| `reference` holds | Generate |
| --- | --- |
| one SDMX class with a matching reference type | that type, e.g. `<structure-schema>#/$defs/DataflowReferenceType` |
| several classes | `anyOf` of their reference types |
| one package qualified custom class (e.g. `custom.imf.PivotTable`) | `<structure-schema>#/$defs/CustomStructureInstanceReferenceType`, narrowed by a `pattern` to that class |
| the custom class of an abstract definition (e.g. `custom.imf.Visualisation`) | `<structure-schema>#/$defs/CustomStructureInstanceReferenceType`, not narrowed |
| a class with no dedicated reference type, or `Any` | `<structure-schema>#/$defs/urn` |

```json
{ "id": "dataflow", "maxOccurs": 1, "reference": ["Dataflow"] }
```
```json
"dataflow": { "$ref": "<structure-schema>#/$defs/DataflowReferenceType" }
```

and, for a property that may point at either of two classes:

```json
{ "id": "source", "maxOccurs": 1, "reference": ["Dataflow", "DataStructure"] }
```
```json
"source": {
    "anyOf": [
        { "$ref": "<structure-schema>#/$defs/DataflowReferenceType" },
        { "$ref": "<structure-schema>#/$defs/DataStructureReferenceType" }
    ]
}
```

A target which is the class of an abstract definition admits an instance of any
definition extending it, and the URN of such an instance carries the extending
definition's class (`custom.imf.Chart`), not the abstract one. The set of
extending definitions is open — any agency may add one later — so no pattern can
enumerate them, and whether the referenced instance really is a visualisation is
left to the system. A generator has to resolve the target definition to know
whether it is abstract; if it cannot, it must not narrow the type.

**`indirectReference`** → the value is an identifier, not a URN. The
`targetClass` may be an SDMX class or a package qualified custom class (e.g.
`custom.imf.PivotTableRow`, naming an object within instances of a custom
structure definition); either way the generated type is the same, as the value is
only an identifier:

```json
{ "id": "dimension", "maxOccurs": 1, "indirectReference": { "targetClass": "Dimension", "context": "dataflow" } }
```
```json
"dimension": { "$ref": "<structure-schema>#/$defs/idType" }
```

Whether that identifier actually resolves against the artefact named by `context`
— here, whether `AGE` really is a dimension of the dataflow in the instance's
`dataflow` field — cannot be expressed in JSON Schema. Leave it to the system.

### 5c. Mutually exclusive sets

Each set becomes one `not`/`required` clause on the containing object:

```json
"mutuallyExclusive": [ ["headingCode", "headingText"] ]
```
```json
"not": { "required": ["headingText", "headingCode"] }
```

Read it as "it must not be true that both are present". For a set of more than two
members you need one clause per pair, since `required` means *all of*. A set of
`["a", "b", "c"]` becomes:

```json
"allOf": [
    { "not": { "required": ["a", "b"] } },
    { "not": { "required": ["a", "c"] } },
    { "not": { "required": ["b", "c"] } }
]
```

## 6. What is deliberately not generated

- **URNs of objects inside an instance.** The URN of a row, a glossary term and so
  on is derived from the instance and the object's own id, so it is not reported
  and the generated schema declares nothing for it. A row in an instance is just:

  ```json
  { "id": "AGE_COL", "name": "Age", "dimension": "AGE" }
  ```

  and not `"urn": "urn:sdmx:org.sdmx.infomodel.custom.imf.PivotTableRow=OECD:POP_SEX_AGE(1.0.0).AGE_COL"`,
  even though that is the URN the object has. The class in that URN is **the
  class name of the definition followed by the class name of the custom type**,
  in the package of the definition: `RowColType` declares the class name `Row`
  in a definition whose class name is `PivotTable`. The URN of a nested object
  does not otherwise say which class of instance it is in, so without the prefix
  a `Row` of a pivot table `OECD:POP(1.0.0)` and a `Row` of some other custom
  structure `OECD:POP(1.0.0)` would have the same URN. With it, the class name
  of a custom type only has to be unique within its own definition, and the
  agency is responsible for a derived class not being the same as the class of
  another definition it maintains. This derived, package qualified class is also
  what a `targetClass` names (`custom.imf.PivotTableRow`). The instance itself,
  being maintainable, may still carry its own URN in `links` in the usual way.
- **Ordering.** JSON object members are unordered, and property order in a CSD
  carries no meaning in JSON.
- **Uniqueness of ids** among sibling identifiable objects, and **resolution** of
  indirect references. Both are the system's job.

# Extending the SDMX JSON Schema

The generated schemas each validate one instance object. To validate a whole
message you need a small wrapper that applies the official schema to the message
and the right generated schema to each instance. `csd_validation-schema.json` in
this folder is a worked example, holding two CSDs.

A system composes this file at runtime from the CSDs it currently knows about,
and regenerates it whenever that set changes. It is the JSON counterpart of
`csd_validation.xsd` in the SDMX-ML samples, which does the same job with one
`xs:import` per known CSD.

It has two parts, combined with `allOf` so that both apply to the same message:

**Part one** references the official structure schema:

```json
{ "$ref": "https://json.sdmx.org/2.2/sdmx-json-structure-schema.json" }
```

**Part two** navigates to `data` → `customStructures`, where the instances are
grouped in one array per class, and adds one entry per known class. The entry is
named by the class qualified by its URN package, which is derived from the CSD:
`custom`, or `customscheme` when the base is `ItemScheme`, then the agency of
the CSD in lower case, then its `sdmxClassName`. An abstract definition has no
instances and no generated schema, so it contributes nothing.

```json
"custom.imf.PivotTable": {
    "items": {
        "properties": {
            "customStructureDefinition": {
                "pattern": "^urn:sdmx:org\\.sdmx\\.infomodel\\.csd\\.CustomStructureDefinition=IMF:PIVOT_TABLE\\("
            }
        },
        "allOf": [
            {
                "if": {
                    "properties": {
                        "customStructureDefinition": {
                            "const": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0)"
                        }
                    },
                    "required": ["customStructureDefinition"]
                },
                "then": { "$ref": "urn:sdmx:org.sdmx.infomodel.csd.CustomStructureDefinition=IMF:PIVOT_TABLE(1.0.0)" }
            }
        ]
    }
}
```

Each entry does two things. The `pattern` requires every instance reported
under the class to reference some version of the definition of that class, so
that an instance filed under the wrong class is rejected. The `allOf` then holds
one `if`/`then` per known version of that definition, which routes the instance
to the generated schema of the version it references.

Six points are worth understanding before you write your own:

- **The class is in the message, the version is in the instance.** The name of
  the field says what kind of structure an instance is — it is the JSON
  counterpart of the element name in SDMX-ML, and of `codelists` or `dataflows`
  for the standard artefacts — but it is independent of the version of the
  definition. The `customStructureDefinition` of the instance is still what
  selects the schema.

- **The conditionals are combined with `allOf`, not `oneOf`.** Each is evaluated
  independently, and an `if` that does not match simply contributes nothing.
  `oneOf` would require exactly one branch to succeed, which breaks the moment a
  message contains instances of two different versions of a CSD — each instance
  would fail the branch belonging to the other one.
- **`"required": ["customStructureDefinition"]` inside the `if` is essential.**
  JSON Schema's `properties` says nothing about fields that are absent, so
  without it an instance with no definition reference would satisfy the `const`
  vacuously and match *every* branch at once.
- **Unknown definitions are allowed through.** An instance under a class you do
  not know has no entry, and an instance referencing a version you do not hold
  matches no `if`, so only part one applies to it. This is the lax
  behaviour, and it is a feature: you do not need every agency's CSDs to process a message.
- **The `const` and the `$ref` are the same string.** Because a generated schema
  is identified by the URN of the CSD it came from, the value you match on is the
  value you dispatch to. Composing this file is then just a loop over the
  definitions the system holds.
- **The version is part of the key.** Because the URN includes `(1.0.0)`,
  instances of different versions of the same definition can appear in one
  message and each is routed to its own generated schema.

Because the dispatch reads `customStructureDefinition`, that field must be present
on every instance you want checked in depth. It is mandatory for every instance
which is not a stub — `CustomStructureInstanceType` requires it, and a reader
cannot resolve the definition without it — but it is worth being aware that a
full instance which omits it is not merely invalid, it is also unrouted, so its
content goes unchecked. A stub may omit it, and is then checked by part one
alone, which is all a stub needs; a stub which does carry it is routed like any
other instance, and the generated schema accepts it because its mandatory
properties apply only to a full instance (section 2). The instance's *own* URN
plays no part in this and need not be present.

# Examples

Five custom structure definitions — one of each SDMx `base`, one which references
the instances of those two, and an abstract definition with one which extends
it — with the derived schema and a conforming instance for each non-abstract
one. They are the JSON equivalents of the samples in
`Custom Structure Definition` in the [sdmx-ml](https://github.com/sdmx-twg/sdmx-ml)
repository, so the two formats can be compared side by side.

| File | What it is |
| --- | --- |
| `pivot_table_csd.json` | A CSD with `base: Maintainable`, defining a pivot table layout over a dataflow. Shows all four property representations, an `extendsType` chain (`SliceType` extends `RowColType`) and a `mutuallyExclusive` set. |
| `pivot_table_1.0.0-schema.json` | The schema derived from it, following the rules above. |
| `pivot_table_instance.json` | A pivot table maintained by OECD, conforming to the IMF definition. |
| `custom_item_scheme_csd.json` | A CSD with `base: ItemScheme`, defining a glossary. Shows the reserved `items` property, a multilingual property, and a custom type that references itself to build a hierarchy. |
| `glossary_1.0.0-schema.json` | The schema derived from it. |
| `glossary_instance.json` | A glossary maintained by ECB, conforming to the IMF definition. |
| `dashboard_csd.json` | A CSD maintained by OECD whose panels reference the instances of the two IMF definitions above: a `reference` to a `custom.imf.PivotTable` and to a `customscheme.imf.Glossary`, and `indirectReference`s to a `custom.imf.PivotTableRow` and a `customscheme.imf.GlossaryTerm` within them. Also shows an indirect reference whose context is a property of the definition rather than a sibling. |
| `dashboard_1.0.0-schema.json` | The schema derived from it, showing how a custom target class becomes a pattern-narrowed `CustomStructureInstanceReferenceType`. |
| `dashboard_instance.json` | A dashboard maintained by ECB, conforming to the OECD definition, over the pivot table and glossary instances above. |
| `visualisation_csd.json` | An abstract CSD (`isAbstract: true`) holding the properties and custom type common to visualisations of a dataflow. It has no derived schema and no instances. |
| `chart_csd.json` | A CSD whose `base` is a reference to the abstract one, adding its own properties, extending an inherited custom type and using an inherited property as the context of an indirect reference. |
| `chart_1.0.0-schema.json` | The schema derived from it, with the inherited content flattened in. |
| `chart_instance.json` | A chart maintained by OECD, conforming to the IMF `CHART` definition. |
| `csd_validation-schema.json` | The wrapper described in the previous section, covering the four non-abstract definitions. |

To validate the four instances in full, run them against
`csd_validation-schema.json` with any JSON Schema draft 2019-09 validator. The
generated schemas are identified by URN, so register them with the validator
from these files rather than expecting it to fetch them; the
`https://json.sdmx.org/2.2/...` references to the official structure schema
resolve to `schemas/structure_message/` in this repository. Running them against
`../../../schemas/structure_message/sdmx-json-structure-schema.json` instead
checks the maintainable parts and the reference to the definition only — a useful
way to see the difference the derived schemas make.

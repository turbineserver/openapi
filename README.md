# openapi

The [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.1) document of a
[turbine](https://github.com/turbineserver/turbine) router's routes, made from what they say of
themselves to `Router.endpoints()`, and a route serving it. Nothing is written twice: the paths and
parameters come from the routes' patterns and handlers' types, the texts from each route's `about`, and
the schemas of JSON bodies and replies from [json-body](https://github.com/turbineserver/json-body)'s
`Json[T]` and its other reply types.

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.27" }
  openapi { git = "github.com/turbineserver/openapi", version = "0.0.7" }
  json-body { git = "github.com/turbineserver/json-body", version = "0.0.9" }
  json { git = "github.com/avin-lang/json", version = "0.0.13" }
}
```

## Using it

```avin
import dev.avinlang.json.{JsonDecoder, JsonEncoder}
import dev.turbineserver.json_body.{Created, Json}
import dev.turbineserver.openapi
import dev.turbineserver.openapi.Info
import dev.turbineserver.turbine.{About, get, post, router}

data NewUser(name: string, email: string) derives JsonDecoder

data User(id: long, name: string) derives JsonEncoder

val api = router
  post("/users", (u: Json[NewUser]) -> Created(User(1, u.value.name)), about = "Sign up")
  get(
    "/users/:id",
    (id: long) -> if id == 1 then Some(Json(User(id, "Ada"))) else None,
    about = About("One user", tags = ["users"], name = "findUser", parameters = {"id": "Their number"}),
  )

val doc = openapi.document(api, Info("Users", "1.0.0"))
```

`document` answers a `Result`: the document as a JSON value of the json package, or every problem
that keeps the routes from having one. Its paths are:

```json
{
  "/users": {
    "post": {
      "summary": "Sign up",
      "requestBody": {
        "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.NewUser"}}},
        "required": true
      },
      "responses": {
        "201": {
          "description": "Created",
          "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.User"}}}
        }
      }
    }
  },
  "/users/{id}": {
    "get": {
      "tags": ["users"],
      "summary": "One user",
      "operationId": "findUser",
      "parameters": [
        {
          "name": "id",
          "in": "path",
          "description": "Their number",
          "required": true,
          "schema": {"type": "integer", "format": "int64"}
        }
      ],
      "responses": {
        "200": {
          "description": "OK",
          "content": {"application/json": {"schema": {"$ref": "#/components/schemas/app.User"}}}
        },
        "404": {"description": "Not Found"}
      }
    }
  }
}
```

and `components/schemas` has `app.NewUser` and `app.User`, the JSON Schemas of what the decoder reads
and the encoder writes, for a program whose module is `app`.

**Serving it.** `served` is the router with a `GET` route answering its document, as compact JSON of the
type `application/json`; the route is not in the document it serves. `at` is `/openapi.json` unless
given:

```avin
val app = openapi.served(api, Info("Users", "1.0.0"), at = "/openapi.json")
```

`handler(document)` is the route's handler alone, for a document made once and served where the
program chooses.

**Info and servers.** `Info(title, version, description)` is the document's `info`, the version being the
API's own; `document` and `served` take `servers`, each a `Server(url, description)`:

```avin
import dev.turbineserver.openapi.Server

val described = openapi.document(
  api,
  Info("Users", "1.0.0", description = "Everyone who signed up"),
  servers = [Server("https://api.example.com", "Production")],
)
```

## What the document says

| A route's | Is |
| --- | --- |
| pattern | its path, each `:name` and `*name` segment as `{name}`, mount prefixes included |
| method | the operation of its path; a method OpenAPI 3.1 has no operation for (any but `GET`, `PUT`, `POST`, `DELETE`, `OPTIONS`, `HEAD`, `PATCH`, `TRACE`) is left out |
| `About` | the operation's `summary`, `description`, `tags` and `operationId`, each left out where empty |
| parameters | `path` parameters, always required, then `query` and `header` parameters in the order the handler first reads them, required where the field has no default and is no `Option`, each with its description |
| body | the `requestBody`, required, with a media type for each `Content` it reads, or `*/*` where it says none, such as a streamed body |
| answers | the `responses`, by status in order: a `string`'s or a `Json[T]`'s `200`, a `Created[T]`'s `201`, an `Accepted[T]`'s `202`, a `unit`'s `204`, an `Option`'s `404` |

**Headers.** A header a handler reads through a type that `derives Headers` is a `header` parameter,
named in lower case. OpenAPI 3.1 ignores a header parameter named `Accept`, `Content-Type` or
`Authorization`, in any case, so the document leaves those three out: the media types of the request
body and the responses say the first two, and the last belongs to a security scheme, which the
document does not declare.

```avin
import dev.turbineserver.turbine.{HeaderName, Headers}

data Client(
    @HeaderName("X-Request-ID") requestId: Option[string],
    authorization: string,
) derives Headers

val account = router
  get("/me", (c: Client) -> c.authorization)
```

The handler reads both headers, and the operation's `parameters` are the one:

```json
[{"name": "x-request-id", "in": "header", "required": false, "schema": {"type": "string"}}]
```

**Parameter schemas.** A parameter's schema is what the type it is read as says of itself, turbine's
`ParamSchema`, written as a JSON Schema:

| The type's value | The schema |
| --- | --- |
| `TextValue(pattern, minLength, maxLength)` | `"type": "string"`, with `pattern`, `minLength` and `maxLength` where given |
| `IntegerValue(minimum, maximum)` | `"type": "integer"`, with `minimum` and `maximum` where given |
| `RealValue(minimum, maximum)` | `"type": "number"`, with `minimum` and `maximum` where given; an infinity or a NaN is no bound |
| `BoolValue` | `"type": "boolean"` |
| `ChoiceValue(choices)` | `"type": "string"`, with the choices as its `enum` |

The type's `format` and `description` are the schema's where it gives them; the description an `About`
gives a parameter is the parameter's own. So an `int` is an `integer` of the format `int32`, a `long`
of `int64`, a `real` a `number` (`double`), a `Uuid` a `string` (`uuid`), and an `Option` has the schema
of what it holds. A type of the program's own says its schema as a `ParamType`, and one read from the
path through its `Input`'s `valueSchema`:

```avin
import avin.net.http.{FromParam, ServerRequest}
import dev.turbineserver.turbine.{
  ChoiceValue, FromSegment, Input, IntegerValue, ParamSchema, ParamType, Query, Source, StatusError
}

data MemberId(n: long)

impl FromParam for MemberId
  static parse(text: string) -> Option[MemberId] =
    text.toLongOption.filter(n -> n >= 1).map(n -> MemberId(n))
  static kind() -> string = "a member's number"

impl ParamType for MemberId
  static paramSchema() -> ParamSchema =
    ParamSchema(IntegerValue(minimum = Some(1)), "int64", "A member's number")

impl Input for MemberId
  static source() -> Source = FromSegment
  static read(r: ServerRequest, param: string) -> Result[MemberId, StatusError] =
    long.read(r, param).map(n -> MemberId(n))
  static valueType() -> Option[FieldType] = long.valueType()
  static valueSchema() -> Option[ParamSchema] = Some(MemberId.paramSchema())

data MemberOrder
  Newest
  Oldest

impl FromParam for MemberOrder
  static parse(text: string) -> Option[MemberOrder] = text match
    "newest" -> Some(Newest)
    "oldest" -> Some(Oldest)
    _ -> None
  static kind() -> string = "newest or oldest"

impl ParamType for MemberOrder
  static paramSchema() -> ParamSchema = ParamSchema(ChoiceValue(["newest", "oldest"]))

data MemberPage(order: MemberOrder = Newest, after: Option[MemberId]) derives Query

val members = router
  get("/members/:id", (id: MemberId, p: MemberPage) -> s"member ${id.n}")
```

The operation's `parameters` are:

```json
[
  {
    "name": "id",
    "in": "path",
    "required": true,
    "schema": {"type": "integer", "minimum": 1, "format": "int64", "description": "A member's number"}
  },
  {
    "name": "order",
    "in": "query",
    "required": false,
    "schema": {"type": "string", "enum": ["newest", "oldest"]}
  },
  {
    "name": "after",
    "in": "query",
    "required": false,
    "schema": {"type": "integer", "minimum": 1, "format": "int64", "description": "A member's number"}
  }
]
```

A parameter nothing says the type of, as a raw handler's, is a `string`, since a parameter is text, and
so is a `ParamType` that gives no `paramSchema`. A parameter read as several types whose schemas differ
is all of them (`allOf`). A `*name` parameter's value may hold `/`, which an OpenAPI path parameter does
not; a reader takes `{name}` as the rest of the path.

**Responses.** An answer whose status its type does not decide, as a `JsonStatus[T]` reply's, which is
its value's, is the `default` response, after the numbered ones. Each is described by its status's reason
phrase, `default` by "The reply". Answers of one status are one response, and contents of one type in
it one media type, of any of their schemas (`anyOf`) where they carry different ones. A raw `Handler`
says nothing of what it answers, and its operation has no `responses`, which OpenAPI 3.1 allows.

**Schemas.** A `Content` carrying the json package's `JsonSchema`, as json-body's do, is its media
type's schema. Each definition of a schema becomes a component of `components/schemas`, and every
`$ref` to it refers to the component:

- A definition is a component under its name, `app.User`, with every character a component's name may
  not hold, such as the brackets of `app.Box[int]`, as `_`: `app.Box_int_`.
- One type in several schemas is one component.
- A field's schema is what the json package says of its type: an `int` and a `long` are an `integer`
  with the type's `minimum` and `maximum`, a `BigInt` an `integer` with neither, and a `Date`, an
  `Instant`, a `Uuid` or a `Url` a `string` of the format `date`, `date-time`, `uuid` or `iri`. An
  `Option` is what it holds or `null`, and so is an `Option` of an `Option`, whose field is never
  required. A field of a ranged or predicate type is described as its base, so a field of `type
  Percent = int within 0..100` is an `integer` with an `int`'s `minimum` and `maximum`, not `0` and
  `100`; the decoder still refuses a value outside the range.
- A type a body reads and a reply writes is described twice, since a decoder's objects may hold keys no
  field has and an encoder's may not, so it is two components: `app.User-Input` for the one read and
  `app.User-Output` for the one written, each referring to its own side's.
- Two different schemas that would be one component, such as two hand-written schemas of one name, are
  a `SchemaClash` naming it.

The document is the same every time for the same routes: paths in the order of their templates, the
operations of a path in the order OpenAPI lists them, components in the order of their names.

## Hosts

A router with `host` subtrees answers different routes for different hosts. `document` describes one
site: the routes outside every `host` unless `host` is given, and otherwise the routes of the host
pattern it names, compared as turbine compares a host, without regard to case or a trailing `.`:

```avin
import dev.turbineserver.turbine.host

val sites = router
  get("/", () -> "home")
  host("api.example.com", api)

val apiDoc = openapi.document(sites, Info("Users", "1.0.0"), host = Some("api.example.com"))
```

`served` serves the document of the routes outside every `host`.

## Problems

A router has no document where:

| Problem | Is |
| --- | --- |
| `SchemaClash(name)` | two different schemas would be the component `name` |
| `TemplateClash(first, second)` | two paths differ only in their parameters' names, `/users/{id}` and `/users/{name}`, which OpenAPI takes to be one path |
| `DuplicateOperationId(name)` | two routes' `About`s give the same `name`, which OpenAPI requires to be unique |

Each has a `message`. Every problem is given, in that order.

## Tests

`avin test` runs `tests/document.avin` (whole documents of paths, parameters, texts, mounts, hosts and
the served route), `tests/parameters.avin` (the schemas of parameters), `tests/schemas.avin` (bodies
and replies with their schemas as components, and the problems), `tests/field_types.avin` (the
schemas of numbers, formats and nested `Option`s) and `tests/readme.avin` (this file's examples). Every document a test makes is also checked
against the rules of OpenAPI 3.1 the add-on relies on.

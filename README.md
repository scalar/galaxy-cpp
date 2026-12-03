# Scalar Galaxy

This library provides convenient access to the Scalar Galaxy REST API from C++.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Header files](#header-files)
- [Building requests](#building-requests)
- [File uploads and downloads](#file-uploads-and-downloads)
- [Webhooks](#webhooks)
- [Async](#async)
- [Custom transport](#custom-transport)
- [Examples](#examples)
- [Authentication](#authentication)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)

<br />

## Installation

Add the SDK to your CMake project with `FetchContent`. It needs a C++20 compiler and CMake 3.20 or newer, and finds nlohmann/json 3.11 and libcurl on the system:

```cmake
include(FetchContent)
FetchContent_Declare(
  scalar_galaxy
  GIT_REPOSITORY https://github.com/scalar/galaxy-cpp.git
  GIT_TAG main
)
FetchContent_MakeAvailable(scalar_galaxy)

target_link_libraries(my_app PRIVATE scalar_galaxy::scalar_galaxy)
```

Or install it once and use it through `find_package`:

```cmake
find_package(scalar_galaxy CONFIG REQUIRED)

target_link_libraries(my_app PRIVATE scalar_galaxy::scalar_galaxy)
```

To build and install the SDK on its own, run this from its root. `-DSCALAR_GALAXY_FETCH_DEPS=ON` downloads nlohmann/json when the system has no copy:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build
```

Or install it with vcpkg, through the overlay port it ships under `packaging/vcpkg/ports/scalar-galaxy`, listed in your project's `vcpkg.json`:

```json
{
  "dependencies": ["scalar-galaxy"]
}
```

Point vcpkg at the SDK's ports when you configure. The default `curl` feature builds the libcurl transport; list `{ "name": "scalar-galaxy", "default-features": false }` instead to leave it out:

```sh
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" -DVCPKG_OVERLAY_PORTS=path/to/sdk/packaging/vcpkg/ports
```

Then use it through `find_package`:

```cmake
find_package(scalar_galaxy CONFIG REQUIRED)

target_link_libraries(my_app PRIVATE scalar_galaxy::scalar_galaxy)
```

Or package it with Conan 2, which adds it to your local Conan cache. Run this from the SDK's root:

```sh
conan create . -s compiler.cppstd=20 --build=missing
```

Require it from your project's `conanfile.txt`:

```ini
[requires]
scalar_galaxy/[>=0.0.0]

[generators]
CMakeDeps
CMakeToolchain
```

Install it with C++20 in the profile (`-o scalar_galaxy/*:with_curl=False` leaves the libcurl transport out):

```sh
conan install . -s compiler.cppstd=20 --build=missing --output-folder=build/conan
```

Configure your project with the toolchain Conan wrote:

```sh
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
```

Then use it through `find_package`, under the same names as the CMake package:

```cmake
find_package(scalar_galaxy CONFIG REQUIRED)

target_link_libraries(my_app PRIVATE scalar_galaxy::scalar_galaxy)
```

<br />

## Usage

```cpp
#include "scalar_galaxy/scalar_galaxy.hpp"

scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
}};

auto result = client.planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0});
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Header files

`scalar_galaxy/scalar_galaxy.hpp` includes the whole SDK. To parse less of it, include the headers that declare what you use, each under `scalar_galaxy/`:

- `client.hpp`, `async_client.hpp`, `client_options.hpp`, `version.hpp`.
- `core/*.hpp`: the runtime vocabulary (errors, request options, transports, streams, dates).
- `models/<type>.hpp`: one header per declared type name, aliases included.
- `resources/<accessor path>.hpp`: the resource an accessor chain reaches, and its async mirror under `resources/async/`.

Transitive includes are not guaranteed: a later release may stop including one header from another, so include the header that declares each name you use, or the umbrella. Calling through `client.planets()` takes `resources/planets.hpp` beside `client.hpp`, which declares the resource classes its accessors return without defining them. Forward-declaring SDK types is not supported, and the private headers under `src/detail/` are never installed. Names in `scalar_galaxy::detail` are never part of the SDK's interface, even where an installed header declares them.

<br />

## Building requests

Models, params structs and options are aggregates, filled with designated initializers in declaration order. Building one never throws; sending it may.

Members are declared in the order the API lists its properties and parameters, and C++ accepts designated initializers only in declaration order. So an API change that does nothing but reorder an object's properties or an operation's parameters still breaks code that sets them, even in a release whose version number promises compatibility, while a property the API adds is a new member that existing initializers simply leave at its default.

Every method takes its positional path parameters, then one params struct, then the request options. The params struct holds everything else the request sends: the other path parameters, the query, header and cookie parameters, and the body. An object body with declared properties, inline or a model the SDK is configured with, spreads its properties into members of their own, so a property the API adds to it is a new member; typed `additionalProperties` beside them is one more member, `additional_properties`, whose entries are sent beside the declared members (a declared member that is set wins over an entry of the same name, and for a JSON body `RequestOptions::extra_body` wins over both). Any other body (a list, a map, a union, a scalar, a file, an object with no declared properties) is one member, named after its model when it has one (`.pet`) and `body` otherwise unless the API names it. Every method takes a params struct, even one with no parameters yet, so a parameter the API adds later is a new member rather than a new argument; the struct defaults to `{}` when none of its members is required. A body held whole as a model that has a required member other than a constant is itself required, even where the API marks the body optional.

A request position that holds a model (a nested object, a union arm, a map value, a parameter, or a body held whole) takes the model's `<Model>Param` request type (`UserParam` for `User`), which holds what the request sends: the model's `writeOnly` members, a nested model through its own `<Model>Param` type, and none of its `readOnly` members but a discriminator the request needs. Responses decode into the model. Every request position takes it, even where the two types hold the same members today, so a `readOnly` or `writeOnly` property the API adds later is a member added to one of the two, never a member that changes type.

A member wrapped in `std::optional` takes its value directly for a scalar, but a container or another model has to be spelled out, because a braced list would go to `std::optional` itself: write `.tags = std::vector<std::string>{"a", "b"}`, not `.tags = {"a", "b"}`. `.tags = {}` leaves the member unset.

An enum is a value class with a `k`-prefixed constant per value (`if (value.status == Status::kActive)`). A value the SDK does not know reads as `kUnrecognized` and is sent back unchanged. A union is a class over `std::variant`: build it with the `from_<arm>` factory every arm has (`Id::from_string("abc")`); an arm whose type no other arm holds also converts implicitly from a value of exactly that type, unless it holds a string, a number or a boolean (nullable or not) or untyped `Json`; build from anything else through the factory. A number factory takes only a type whose every value the arm holds, so cast a `size()` to the type the arm holds. Read a union through the accessor for an arm, which returns a pointer (`nullptr` when the union holds another arm), or through `visit`. A union can gain an arm in a later release, and a visitor with one overload per arm then stops compiling, so give a visitor a generic fallback (`[](const auto&) { … }`). An enum or union never given a value is refused with `RequestError` when it is sent.

A member that is both optional and nullable is `scalar_galaxy::Nullable<T>`, which keeps absent and `null` apart: `= nullptr` sends `null`, and `= {}` leaves the member out. An inline object is a type of its own, named after the member it came from and reachable under its nested spelling too (`Order::Discount` names `OrderDiscount`), and a constant member already holds its value.

Models that contain each other hold those members in `scalar_galaxy::Indirect<T>`, a box that copies deeply and starts empty. Build one from a named value (`.parent = Node{.label = "root"}`); a box left empty is refused with `RequestError` when the request is sent.

Never assign an object from a value it owns (`node = node.children[0];`): assignment destroys the source while it is still being read. Copy it into a temporary first (`node = Node(node.children[0]);`). Unknown JSON members of a decoded model are kept in `extra_fields` and sent back when the model is written, so read-modify-write keeps them. A model with typed `additionalProperties` beside declared properties reads each member it does not declare into `additional_properties` when the value has the map's type, and into `extra_fields` otherwise, so a decode neither fails on one nor drops it. Values the SDK does not type are `scalar_galaxy::Json`.

<br />

## File uploads and downloads

A file is sent as a `scalar_galaxy::FileUpload`: `FileUpload::from_path(path)`, `from_bytes(bytes)` or `from_stream(std::move(stream))`, each with an optional file name and media type. A path or bytes upload is opened again for every attempt, so the request can be retried; a stream upload is read once, so a request carrying one is never retried. Sending an empty `FileUpload` where a file is written, or one whose file cannot be read, throws `RequestError`.

<br />

## Webhooks

Each webhook method takes a delivery's body, exactly as received, and the request's headers (its decode-only twin, below, takes the body alone), and decodes the body. A method that unwraps a single event returns that event's type rather than a union of events, under the method's own `<Method>WebhookEvent` name, so a delivery of any other event is decoded as that event. A body that is not JSON throws `DecodeError`. A method that verifies checks the Standard Webhooks signature first, with the secret in `ClientOptions::webhook_secret` (else `SCALAR_WEBHOOK_SECRET`): a delivery that does not verify, or a client with no secret, throws `scalar_galaxy::WebhookVerificationError`. Passed a secret as a third argument, it verifies with that one instead and never reads the client's, throwing when the delivery does not verify under it or it is not a usable key. `scalar_galaxy::verify_webhook_signature` checks a delivery on its own. A method that verifies can also have a verify-only method, listed below with it (`verify_signature`, or the name the config gives it; `<method>_<companion>`, such as `<method>_verify_signature`, where the class already uses that name, as a second webhook method on the same class does), which takes the same arguments, checks the signature the same way and throws the same error, but decodes nothing and returns nothing. Every method has a decode-only twin, listed below with it (`parse_unsafe`, or the name the config gives it; `<method>_unverified` where the class already uses that name, as a second webhook method on the same class does), which takes the body alone and checks nothing: use it only for a delivery whose signature was already checked. It does not authenticate the sender, so never call it on a delivery from an untrusted source. The webhook methods are reachable from `client.async()` too, along the same accessors; they do no I/O, so they return the event (a verify-only method returns once the delivery verifies) rather than a future.

```cpp
// The delivery as your HTTP server received it: the raw body, and every request header.
scalar_galaxy::Headers headers;
for (const auto &field : request.headers) {
  headers.add(field.name, field.value);
}
auto event = client.webhooks().unwrap(request.body, headers);

// The same delivery, verified with a secret of your own instead of the client's.
const std::string my_webhook_secret = "whsec_..."; // As the provider issued it.
auto checked = client.webhooks().unwrap(request.body, headers, my_webhook_secret);

// Check the signature alone, without decoding the body.
client.webhooks().verify_signature(request.body, headers);

// A delivery whose signature was already checked: decode it without checking again.
auto decoded = client.webhooks().parse_unsafe(request.body);
```

- `client.webhooks().unwrap()` returns `scalar_galaxy::models::UnwrapWebhookEvent`; its verify-only method is `verify_signature()`; its decode-only twin is `parse_unsafe()`.

<br />

## Async

`client.async()` returns a `scalar_galaxy::AsyncClient` with the same resources and methods, each operation running on the client's executor (a four-thread pool by default, see `ClientOptions::executor`), while webhook methods, which do no I/O, run on the calling thread and return the event. An operation returns a `std::future` whose `get()` returns the result or rethrows the error, or, given a callback after the request options, calls it on an executor thread with the ready future. A callback may capture move-only values; an exception it lets escape goes to `ClientOptions::on_unhandled_exception`. An async call takes its arguments by value, so nothing it reads can dangle while it runs.

```cpp
// A future.
auto pending = client.async().planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0});
auto result = pending.get();

// A callback, given the ready future on an executor thread.
client.async().planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0}, {},
                              [](std::future<::scalar_galaxy::models::PlanetListResponse> done) {
                                try {
                                  auto result = done.get();
                                } catch (const scalar_galaxy::Error &error) {
                                  std::cerr << error.what() << '\n';
                                }
                              });
```

<br />

## Custom transport

Requests go through a `scalar_galaxy::Transport`, which moves one request's bytes to the server and the response's bytes back. Auth, retries, error mapping and decoding all happen above it, so a transport of your own (another HTTP stack, a proxy, a recorder) only implements `send`. It must return a 3xx response as it is rather than follow it: the runtime follows redirects itself, dropping credentials once one leaves the request's origin. It must be thread-safe: concurrent calls on one client share it. This one logs each attempt and hands it to the libcurl transport:

```cpp
#include "scalar_galaxy/core/curl_transport.hpp"

#include <iostream>
#include <memory>
#include <utility>

/// Logs each request and its status, and leaves sending it to the transport it wraps.
class LoggingTransport final : public scalar_galaxy::Transport {
public:
  explicit LoggingTransport(std::shared_ptr<scalar_galaxy::Transport> inner) : inner_(std::move(inner)) {}

  scalar_galaxy::HttpResponse send(const scalar_galaxy::HttpRequest &request) override {
    std::cerr << scalar_galaxy::method_name(request.method) << ' ' << request.url << '\n';
    auto response = inner_->send(request);
    std::cerr << "  -> " << response.status << '\n';
    return response;
  }

private:
  std::shared_ptr<scalar_galaxy::Transport> inner_;
};

scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
    .transport = std::make_shared<LoggingTransport>(std::make_shared<scalar_galaxy::CurlTransport>()),
}};
```

`scalar_galaxy::MockTransport` answers from a queue instead and records every request, for tests that should not touch the network.

<br />

## Examples

`examples/` holds small programs built around the calls this README shows. Configure with `-DSCALAR_GALAXY_BUILD_EXAMPLES=ON` to build them into `examples/` in the build tree:

- `examples/basic.cpp`: one call with the client built from its defaults, its result printed and its errors caught.
- `examples/custom_transport.cpp`: every request sent through a transport that logs it (built only with libcurl).
- `examples/async.cpp`: one call made through a future and then through a callback.

<br />

## Authentication

Pass credentials to the generated client constructor. Environment variables are read automatically when supported by the target runtime.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearer_auth` | `std::optional<std::string>` | - | JWT Bearer token authentication Defaults to BEARER_AUTH. |
| `bearer_auth_provider` | `TokenProvider` | - | Returns the `bearer_auth` token; asked before every attempt and used instead of `bearer_auth`. Must be thread-safe. |
| `basic_auth_username` | `std::optional<std::string>` | - | The username for HTTP Basic authentication. Defaults to BASIC_AUTH_USERNAME. |
| `basic_auth_password` | `std::optional<std::string>` | - | The password for HTTP Basic authentication. Defaults to BASIC_AUTH_PASSWORD. |
| `api_key_header` | `std::optional<std::string>` | - | API key request header Defaults to API_KEY_HEADER. |
| `api_key_query` | `std::optional<std::string>` | - | API key query parameter Defaults to API_KEY_QUERY. |
| `api_key_cookie` | `std::optional<std::string>` | - | API key browser cookie Defaults to API_KEY_COOKIE. |
| `o_auth2` | `std::optional<std::string>` | - | OAuth 2.0 authentication Defaults to SCALAR_O_AUTH2. |
| `o_auth2_provider` | `TokenProvider` | - | Returns the `o_auth2` token; asked before every attempt and used instead of `o_auth2`. Must be thread-safe. |
| `open_id_connect` | `std::optional<std::string>` | - | OpenID Connect Authentication Defaults to SCALAR_OPEN_ID_CONNECT. |
| `open_id_connect_provider` | `TokenProvider` | - | Returns the `open_id_connect` token; asked before every attempt and used instead of `open_id_connect`. Must be thread-safe. |

Declared schemes:

- `bearerAuth` bearer token
- `basicAuth` basic authentication
- `apiKeyHeader` API key in header `X-API-Key`
- `apiKeyQuery` API key in query `api_key`
- `apiKeyCookie` API key in cookie `api_key`
- `oAuth2` OAuth2/OpenID Connect
- `openIdConnect` OAuth2/OpenID Connect

<br />

## Errors

A response outside 2xx throws `scalar_galaxy::ApiError`, or the subclass for its status (`NotFoundError`, `RateLimitError`, ...), carrying the status, headers and body (as much of it as arrives within its first 64 KiB and the timeout: a body cut short is kept as a string of what was read, so `body_as` and `problem_details` cannot decode it). A request that cannot be built as given (an empty path parameter, an enum or union value never set, a required path, query, header or cookie value carried as `Json` left unset, a number that is not finite, or a credential the operation requires and the client does not hold) throws `RequestError` before anything is sent. A request that never got a response throws `ConnectionError` (or `TimeoutError`, as does a buffered body still arriving after the timeout), and a body that is not JSON, nests more than 512 levels deep, holds a value of the wrong JSON type for its schema or a number its type cannot hold, or is larger than 64 MiB, throws `DecodeError` (a member the body leaves out keeps its default, and an empty body decodes to a default value). Every one derives from `scalar_galaxy::Error`, a `std::runtime_error`.

```cpp
try {
  auto result = client.planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0});
} catch (const scalar_galaxy::NotFoundError &error) {
  std::cerr << "not found: " << error.body().dump() << "\n";
} catch (const scalar_galaxy::ApiError &error) {
  std::cerr << error.status() << ": " << error.what() << "\n";
} catch (const scalar_galaxy::ConnectionError &error) {
  std::cerr << "network error: " << error.what() << "\n";
}
```

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`, `429`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```cpp
scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
    .timeout = std::chrono::seconds{30},
    .max_retries = 3,
}};

// A client sharing the connection pool, with only the timeout changed.
auto patient = client.with_options({.timeout = std::chrono::minutes{2}});
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `std::optional<std::string>` | - | The base URL every request is sent to. |
| `environment` | `std::optional<Environment>` | - | The environment to send requests to, when `base_url` is not set. |
| `timeout` | `std::optional<std::chrono::milliseconds>` | - | How long to wait for the connection, and then for each piece of a response. A buffered response body must also arrive within it once its headers have; downloads and streams are not held to that. |
| `max_retries` | `std::optional<int>` | - | How many times a failed request is retried. |
| `default_headers` | `Headers` | - | Headers sent with every request, over the ones the `SCALAR_CUSTOM_HEADERS` environment variable sets (one `Name: value` per line). A credential's header set in either replaces the configured credential, and a header from either that names no credential follows a redirect to another origin. |
| `default_query` | `QueryParams` | - | Query parameters sent with every request. |
| `remove_headers` | `std::vector<std::string>` | - | Header names no request sends, the SDK's own and a call's `extra_headers` included, except the paging header a list operation sets on its next pages. A credential is not removed this way: leave it unset, in these options and in its environment variable. |
| `transport` | `std::shared_ptr<Transport>` | - | The transport requests go through; `CurlTransport` by default, `MockTransport` for tests. |
| `executor` | `std::shared_ptr<Executor>` | - | Runs the calls made through `async()`; a four-thread `ThreadPoolExecutor` by default, started on the first async call and shared with every client `with_options` derives. |
| `on_unhandled_exception` | `std::function<void(std::exception_ptr)>` | - | Receives what an async callback lets escape; written to stderr by default. |
| `log_level` | `std::optional<LogLevel>` | - | The most detailed messages `logger` receives, from `kOff` to `kDebug`; read from the `SCALAR_LOG` environment variable when unset, else `kOff`. |
| `logger` | `std::function<void(LogLevel, std::string_view)>` | - | Receives each log message with its level; writes each message to stderr by default, its lines after the first indented. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `extra_headers` | `Headers` | - | Extra headers for this call. |
| `extra_query` | `QueryParams` | - | Extra query parameters for this call. |
| `extra_body` | `Json` | - | Members merged into a JSON object body. |
| `remove_headers` | `std::vector<std::string>` | - | Header names this call does not send, on top of the client's `remove_headers`, except the paging header a list operation sets on its next pages. |
| `timeout` | `std::optional<std::chrono::milliseconds>` | - | This call's timeout, instead of the client's. |
| `max_retries` | `std::optional<int>` | - | This call's retry count, instead of the client's. |
| `idempotency_key` | `std::optional<std::string>` | - | Ignored: the API configures no idempotency header to send it in. |
| `base_url` | `std::optional<std::string>` | - | This call's base URL, instead of the client's. |
| `raw_response` | `RawResponse*` | - | Receives the status, headers and body of the response; it must outlive the call (for an async call, until its future is ready or its callback has run). |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Helpers

- Pass `RequestOptions{.raw_response = &raw}` to read the status, headers and body of the response behind a result, or behind a thrown error.
- Decode an error body into a model with `error.body_as<Model>()` (it throws `DecodeError` when the body has another shape), and read an RFC 9457 Problem Details body with `error.problem_details()`.
- Set `ClientOptions::transport` to a `MockTransport` to test code that uses the client without a network: it answers from a queue and records every request.

<br />

## Logging

- Set `ClientOptions::log_level`, or the `SCALAR_LOG` environment variable to `error`, `warn`, `info` or `debug`, to log requests: `kError` logs a request that failed for good (its final status, or the error that kept it from being sent or answered; a request the client refuses to send (no base URL, a credential the operation requires and the client lacks, a token provider that throws) is logged too, while a call an operation refuses before handing it to the client (a required value left unset, such as a path option) and a response body that does not decode are reported by their exception only), `kWarn` adds every retry and the wait before it, `kInfo` every attempt's method, URL, status and duration, and `kDebug` every request's and response's headers and body.
- Messages are written to stderr, one write each, unless `ClientOptions::logger` takes them. A debug message spans several lines (its headers, then its body); every line after the first is indented, and every other control character is written as `\xNN`.
- The credentials the client sends are never logged, nor when the server echoes them back: the headers and query parameters the API's security schemes send them in, `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie` and a URL's user info show as `***`. Such a query parameter is hidden by its name, whatever its value, wherever it follows a `?`, `&` or `;` (written, percent-encoded any number of times over, or a JSON-escaped `&`) and as a field of a URL-encoded form body: a token the server minted in a `Location`, and a URL nested percent-encoded in another parameter's value (a redirect's `return_to`), included. A name nothing precedes, as at the start of a header value (`key=...`), is not hidden. Bodies are logged at `kDebug` only, and only JSON, text, XML and URL-encoded form bodies; any other body shows as its size. In a JSON or form body, a field whose name marks it a secret (`password`, `client_secret`, `access_token`, `api_key`, ...) shows as `***`, but every other field is logged as it is, so keep `kDebug` logs out of shared places.

### Custom logger

Pass a `logger` to send the messages elsewhere. It is called from every thread a request is sent on, so it must be thread-safe.

```cpp
scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
    .log_level = scalar_galaxy::LogLevel::kWarn,
    .logger =
        [](scalar_galaxy::LogLevel, std::string_view message) {
          static std::mutex mutex;
          const std::lock_guard lock(mutex);
          std::clog << message << '\n';
        },
}};
```

<br />

## Requirements

- A C++20 compiler: GCC 11, Clang 14, AppleClang 16, MSVC 19.38 (Visual Studio 2022 17.8) or newer.
- CMake 3.20 or newer.
- nlohmann/json 3.11 or newer, and libcurl for the default transport.
- nlohmann/json is part of the SDK's public interface. The public headers include only `<nlohmann/json_fwd.hpp>`, but the models' `to_json` and `from_json`, `Json::get()` and `Json::set()`, and `ApiError::body_as<T>()` name `nlohmann::json`. Link a prebuilt SDK with the same nlohmann/json release, and the same `JSON_DIAGNOSTICS` setting, as it was built with. The nlohmann/json version the SDK pins changes only in a minor release whose notes say so, and removing nlohmann/json from public signatures would be a major release. A build from source (`add_subdirectory` or FetchContent) uses your project's copy of nlohmann/json, or downloads the pinned release with `-DSCALAR_GALAXY_FETCH_DEPS=ON`. The vcpkg port uses the nlohmann-json your vcpkg baseline provides, and the Conan recipe requires the pinned release.
- Compatibility is promised at the source level only: code that builds against one release builds against a later minor release of the same major version (a later patch release, before 1.0). A property the API adds is a new member, a `readOnly` or `writeOnly` one included: requests spread object bodies and take `<Model>Param` types, so neither changes type (see Building requests). Typed `additionalProperties` the API adds beside declared properties is one new member too, `additional_properties`: a spread body keeps its members, and a model keeps its `extra_fields`, when it has them, beside it. Some API changes alter a C++ declaration your code may name without the version number reflecting it. Among them: properties or parameters the API reorders (see Building requests); a name the SDK numbers to keep it apart from one the API adds (`Name2`, `method_2`); a model nothing used until an operation only sends it, which is then no longer declared itself: as a body its members are spread into the params struct, and nested it is its `<Name>Param` request type (a model named `…Param` or `…Params` keeps its name there); a model already named `…Param` or `…Params` that only requests used until a response returns it, whose request type had that same name and becomes `<Name>Param`; and a method the API adds that returns one member of a schema, which renames the type nested there (reaching it through its owning class, `Owner::Member`, keeps compiling). One API change removes a method instead: a file the API adds to a request body anywhere but as a multipart body's own member (a file property of an object inside the body, typed `additionalProperties` of files, or a file in a JSON or form body) leaves that operation out of the SDK, because the SDK has no way to send a file there; the README then lists it with the operations not generated. The promise covers code that includes the header declaring each name it uses, or the umbrella header: transitive includes are not guaranteed, and forward-declaring SDK types is not supported (see Header files). There is no ABI guarantee between any two releases, so rebuild against each release; a shared build carries the full release version as its `VERSION` and `SOVERSION` for that reason.

Powered by Scalar.

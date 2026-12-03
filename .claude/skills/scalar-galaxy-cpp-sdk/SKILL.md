---
name: scalar-galaxy-cpp-sdk
description: "C++ SDK for Scalar Galaxy API. Use when writing C++ code that calls Scalar Galaxy API with the scalar_galaxy package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Galaxy C++ SDK

Generated C++ client for Scalar Galaxy API, published as `scalar_galaxy`. Use the generated client instead of hand-writing HTTP requests.

## Install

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

## Client setup and authentication

```cpp
#include "scalar_galaxy/scalar_galaxy.hpp"

scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
}};
```

Provide credentials using the options below. Environment variables are read automatically when the target runtime supports them:

- `bearer_auth` (env: `BEARER_AUTH`) — JWT Bearer token authentication
- `bearer_auth_provider` — Returns the `bearer_auth` token; asked before every attempt and used instead of `bearer_auth`. Must be thread-safe.
- `basic_auth_username` (env: `BASIC_AUTH_USERNAME`) — The username for HTTP Basic authentication.
- `basic_auth_password` (env: `BASIC_AUTH_PASSWORD`) — The password for HTTP Basic authentication.
- `api_key_header` (env: `API_KEY_HEADER`) — API key request header
- `api_key_query` (env: `API_KEY_QUERY`) — API key query parameter
- `api_key_cookie` (env: `API_KEY_COOKIE`) — API key browser cookie
- `o_auth2` (env: `SCALAR_O_AUTH2`) — OAuth 2.0 authentication
- `o_auth2_provider` — Returns the `o_auth2` token; asked before every attempt and used instead of `o_auth2`. Must be thread-safe.
- `open_id_connect` (env: `SCALAR_OPEN_ID_CONNECT`) — OpenID Connect Authentication
- `open_id_connect_provider` — Returns the `open_id_connect` token; asked before every attempt and used instead of `open_id_connect`. Must be thread-safe.

## Calling operations

```cpp
#include "scalar_galaxy/scalar_galaxy.hpp"

scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
}};

auto result = client.planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0});
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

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

## Requirements

- A C++20 compiler: GCC 11, Clang 14, AppleClang 16, MSVC 19.38 (Visual Studio 2022 17.8) or newer.
- CMake 3.20 or newer.
- nlohmann/json 3.11 or newer, and libcurl for the default transport.
- nlohmann/json is part of the SDK's public interface. The public headers include only `<nlohmann/json_fwd.hpp>`, but the models' `to_json` and `from_json`, `Json::get()` and `Json::set()`, and `ApiError::body_as<T>()` name `nlohmann::json`. Link a prebuilt SDK with the same nlohmann/json release, and the same `JSON_DIAGNOSTICS` setting, as it was built with. The nlohmann/json version the SDK pins changes only in a minor release whose notes say so, and removing nlohmann/json from public signatures would be a major release. A build from source (`add_subdirectory` or FetchContent) uses your project's copy of nlohmann/json, or downloads the pinned release with `-DSCALAR_GALAXY_FETCH_DEPS=ON`. The vcpkg port uses the nlohmann-json your vcpkg baseline provides, and the Conan recipe requires the pinned release.
- Compatibility is promised at the source level only: code that builds against one release builds against a later minor release of the same major version (a later patch release, before 1.0). A property the API adds is a new member, a `readOnly` or `writeOnly` one included: requests spread object bodies and take `<Model>Param` types, so neither changes type (see Building requests). Typed `additionalProperties` the API adds beside declared properties is one new member too, `additional_properties`: a spread body keeps its members, and a model keeps its `extra_fields`, when it has them, beside it. Some API changes alter a C++ declaration your code may name without the version number reflecting it. Among them: properties or parameters the API reorders (see Building requests); a name the SDK numbers to keep it apart from one the API adds (`Name2`, `method_2`); a model nothing used until an operation only sends it, which is then no longer declared itself: as a body its members are spread into the params struct, and nested it is its `<Name>Param` request type (a model named `…Param` or `…Params` keeps its name there); a model already named `…Param` or `…Params` that only requests used until a response returns it, whose request type had that same name and becomes `<Name>Param`; and a method the API adds that returns one member of a schema, which renames the type nested there (reaching it through its owning class, `Owner::Member`, keeps compiling). One API change removes a method instead: a file the API adds to a request body anywhere but as a multipart body's own member (a file property of an object inside the body, typed `additionalProperties` of files, or a file in a JSON or form body) leaves that operation out of the SDK, because the SDK has no way to send a file there; the README then lists it with the operations not generated. The promise covers code that includes the header declaring each name it uses, or the umbrella header: transitive includes are not guaranteed, and forward-declaring SDK types is not supported (see Header files). There is no ABI guarantee between any two releases, so rebuild against each release; a shared build carries the full release version as its `VERSION` and `SOVERSION` for that reason.

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.

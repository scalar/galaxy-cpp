# Scalar Galaxy C++ API

Complete reference of every operation, grouped by resource. See [the README](./README.md) for usage and configuration.

## Contents

- [`Planets`](#planets)
  - [Get all planets](#get-all-planets)
  - [Create a planet](#create-a-planet)
  - [Get a planet](#get-a-planet)
  - [Update a planet](#update-a-planet)
  - [Delete a planet](#delete-a-planet)
  - [Upload an image to a planet](#upload-an-image-to-a-planet)
- [`CelestialBodies`](#celestialbodies)
  - [Create a celestial body](#create-a-celestial-body)
- [`Authentication`](#authentication)
  - [Create a user](#create-a-user)
  - [Get a token](#get-a-token)
  - [Get authenticated user](#get-authenticated-user)

## Setup

```cpp
#include "scalar_galaxy/scalar_galaxy.hpp"

scalar_galaxy::Galaxy client{{
    .bearer_auth = "My Bearer Auth", // Read from BEARER_AUTH when left unset.
}};
```

## `Planets`

Everything about planets

### Get all planets

It's easy to say you know them all, but do you really? Retrieve all the planets and check whether you missed one.

```cpp
auto result = client.planets().list(::scalar_galaxy::models::PlanetListParams{.limit = 10, .offset = 0});
```

### Create a planet

Time to play god and create a new planet. What do you think? Ah, don't think too much. What could go wrong anyway?

```cpp
auto result = client.planets().create(::scalar_galaxy::models::PlanetCreateParams{.name = "Mars"});
```

### Get a planet

You'll better learn a little bit more about the planets. It might come in handy once space travel is available for everyone.

```cpp
auto result = client.planets().retrieve(1);
```

### Update a planet

Sometimes you make mistakes, that's fine. No worries, you can update all planets.

```cpp
auto result = client.planets().update(1, ::scalar_galaxy::models::PlanetUpdateParams{.name = "Mars"});
```

### Delete a planet

This endpoint was used to delete planets. Unfortunately, that caused a lot of trouble for planets with life. So, this endpoint is now deprecated and should not be used anymore.

```cpp
client.planets().delete_(1);
```

### Upload an image to a planet

Got a crazy good photo of a planet? Share it with the world!

```cpp
auto result = client.planets().upload_image(1);
```

## `CelestialBodies`

Celestial bodies are the planets and satellites in the Scalar Galaxy.

### Create a celestial body

Stars, moons, comets, the occasional rogue asteroid — if it glows or drifts through the void, you can add it here.

```cpp
auto result = client.celestial_bodies().create(::scalar_galaxy::models::CelestialBodyCreateParams{
    .celestial_body = ::scalar_galaxy::models::CelestialBodyParam::from_planet(
        ::scalar_galaxy::models::PlanetParam{.name = "Mars"})});
```

## `Authentication`

Some endpoints are public, but some require authentication. We provide all the required endpoints to create an account and authorize yourself.

### Create a user

Time to create a user account, eh?

```cpp
auto result = client.authentication().create_user(::scalar_galaxy::models::AuthenticationCreateUserParams{
    .name = "Marc", .email = "marc@scalar.com", .password = "i-love-scalar"});
```

### Get a token

Yeah, this is the boring security stuff. Just get your super secret token and move on.

```cpp
auto result = client.authentication().create_token(::scalar_galaxy::models::AuthenticationCreateTokenParams{
    .email = "marc@scalar.com", .password = "i-love-scalar"});
```

### Get authenticated user

Find yourself they say. That's what you can do here.

```cpp
auto result = client.authentication().list_me();
```

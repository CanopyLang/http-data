# canopy/http-data

Data fetching layer with RemoteData types, query caching, stale-while-revalidate, mutations with optimistic updates, and pagination helpers for Canopy applications using The Elm Architecture.

## Overview

This package provides five modules:

- **Data** — Cache management and TEA integration (init, update, subscriptions)
- **Data.RemoteData** — Sum type for representing fetch states (`NotAsked | Loading | Reloading a | Success a | Failure err`)
- **Data.Query** — Query configuration with stale time, gc time, retry, and polling
- **Data.Mutation** — Mutation execution with optimistic updates and cache invalidation
- **Data.Pagination** — Offset-based and cursor-based (infinite scroll) pagination helpers

## Quick Start

```canopy
import Data
import Data.Query as Query
import Data.RemoteData as RemoteData exposing (RemoteData(..))

type alias Model =
    { cache : Data.Cache
    }

type Msg
    = DataMsg Data.Msg

init : ( Model, Cmd Msg )
init =
    let
        ( cache, cmd ) =
            Data.fetch
                (Query.queryKey [ "users", "alice" ])
                (Query.query |> Query.staleTime 60000)
                (fetchUserTask "alice")
                userDecoder
                Data.initCache
    in
    ( { cache = cache }, Cmd.map DataMsg cmd )

view : Model -> Html Msg
view model =
    case Data.get (Query.queryKey [ "users", "alice" ]) userDecoder model.cache of
        NotAsked -> text "Click to load"
        Loading -> text "Loading..."
        Reloading user -> text ("Refreshing " ++ user.name ++ "...")
        Success user -> text user.name
        Failure err -> text "Failed to load"
```

## Installation

```
canopy install canopy/http-data
```

## Dependencies

- canopy/core
- canopy/json
- canopy/http
- canopy/browser
- canopy/time

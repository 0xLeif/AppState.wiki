## State

First the most basic. State is an in-memory value.

![Petrify 2024-01-10 at 4 33 01 PM](https://github.com/0xLeif/AppState/assets/8268288/45a5787d-22a2-4198-b0b6-e237f33ab27e)

## StoredState

Next is StoredState. It works the exact same as State, but its values are stored in UserDefaults.

![Petrify 2024-01-10 at 4 36 47 PM](https://github.com/0xLeif/AppState/assets/8268288/7176e9a5-78ef-479b-8ac9-c0ca01b738ec)

## SyncState

SyncState allows the use of iCloud to sync the state across the user's devices for the app.

![Petrify 2024-01-10 at 4 37 21 PM](https://github.com/0xLeif/AppState/assets/8268288/5c807152-b52f-4924-95da-5f8f95800f29)

## SecureState

SecureState is the first feature suggested by a user of AppState. It stores String values using the Keychain! Easily store your tokens or sensitive information using it!

![Petrify 2024-01-10 at 4 38 25 PM](https://github.com/0xLeif/AppState/assets/8268288/6b5dfa0d-e2d5-4d18-9a79-97edfd2d769f)

## Dependency

Back to a core feature of AppState.. Dependency is great if you have a service or object you want to share across your app. Dependencies using AppState are initialized once and are initialized just in time when it is first used. Dependencies can also be loaded ahead of time.

![Petrify 2024-01-10 at 4 39 46 PM](https://github.com/0xLeif/AppState/assets/8268288/2b37ad79-b09d-4c16-b6b6-c1f2f903a9ca)

## Slice and Constant

Slice and Constant were introduced in 1.5.0 and allow for fine control of AppState values.

![Petrify 2024-01-10 at 4 46 23 PM](https://github.com/0xLeif/AppState/assets/8268288/4e333440-e7d9-4ed2-9d7c-a1b0781f858d)

## OptionalSlice and OptionalConstant

Finally while making this post I found out Optionals were not working as I'd like.. So I implemented OptionalSlice and OptionalConstant to allow for values from optional state. Implemented in 1.6.0.

![Petrify 2024-01-10 at 5 33 46 PM](https://github.com/0xLeif/AppState/assets/8268288/cf8621d1-65f9-419d-928a-187ae98e021a)

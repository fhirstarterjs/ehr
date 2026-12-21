# @fhirstarter/ehr

[![npm][npm-badge]][npm]
[![CI][ci-badge]][ci]
[![Publish][publish-badge]][publish]

[npm-badge]: https://img.shields.io/npm/v/@fhirstarter/ehr
[npm]: https://www.npmjs.com/package/@fhirstarter/ehr
[ci-badge]:
https://github.com/fhirstarterjs/ehr/actions/workflows/ci.yml/badge.svg
[ci]: https://github.com/fhirstarterjs/ehr/actions/workflows/ci.yml
[publish-badge]:
https://github.com/fhirstarterjs/ehr/actions/workflows/publish.yml/badge.svg
[publish]: https://github.com/fhirstarterjs/ehr/actions/workflows/publish.yml

EHR-initiated SMART on FHIR launch with no runtime dependencies. The library
handles discovery, PKCE, and token exchange, then returns an authorization
handoff for your FHIR client or plain `fetch`.

Targets SMART App Launch 2.2.0 (STU 2.2) with SMART v1 backward compatibility.

## Install

```sh
npm install @fhirstarter/ehr
```

Install `vue` or `react` only if you use the corresponding wrapper.

## Quick start

```ts
import { fhirStarter } from "@fhirstarter/ehr"

const auth = await fhirStarter({
   clientId: "your-registered-client-id",
   onProgress: (percent) => updateBar(percent),
   onStatus: (status) => console.log(status),
})
```

`fhirStarter()` returns a new or restored [session](#bring-your-own-client),
or `null` if there's no launch or valid saved session. You can also import
`fhirStarter` as the default export and subscribe separately with `onProgress`
and `onStatus`.

## Session expiry and refresh

Request `online_access` or `offline_access` to ask for a refresh token. If the
EHR issues one, `fhirStarter()` refreshes in the background before expiry and
updates `auth` in place. This public client sends no client secret.

Browser refresh requires CORS for your registered origin on the EHR's token
endpoint (SMART App Launch §2.1.2.4). Many EHRs omit it. Without CORS or a
refresh token, the session ends when the access token expires.

Reloading restores an unexpired access-token snapshot. The refresh token lives
only in memory, so automatic refresh resumes only after a new launch.

Listen for `"expired"` to disable actions that require authorization:

```ts
import { fhirStarter, onStatus } from "@fhirstarter/ehr"

onStatus((status) => status === "expired" && disableSaveButtons())

await fhirStarter()
```

`EhrLaunch` shows a persistent, click-through toast asking the user to close
the app and relaunch from the EHR. Restyle it with `.fs-ehr-expired` and
`.fs-ehr-expired__pill`.

## Bring your own client

`auth` is a flat, data-only object. For `fetch`, use `auth.authHeaders`,
which contains `{ Authorization }` when authenticated and `{}` otherwise:

```ts
import { fhirStarter } from "@fhirstarter/ehr"

const auth = await fhirStarter()
if (auth?.patient) {
   const res = await fetch(`${auth.serverUrl}/Patient/${auth.patient}`, {
      headers: auth.authHeaders,
   })
}
```

For `fhir-kit-client`, configure the client with the current token:

```ts
import Client from "fhir-kit-client"
import { fhirStarter } from "@fhirstarter/ehr"

const auth = await fhirStarter()
if (auth) {
   const kit = new Client({ baseUrl: auth.serverUrl })
   kit.bearerToken = auth.accessToken
}
```

For [`fhirclient`](https://www.npmjs.com/package/fhirclient), pass or spread
`auth.fhirClient` into `FHIR.client(...)`. It includes the current token and
launch context (`patient`, `encounter`, `id_token`):

```ts
import FHIR from "fhirclient"
import { fhirStarter } from "@fhirstarter/ehr"

const auth = await fhirStarter()
if (auth?.patient) {
   const client = FHIR.client(auth.fhirClient)
   const patient = await client.request(`Patient/${client.patient.id}`)
}
```

`auth` also exposes these session and context fields:

- `serverUrl`, `accessToken`, `expiresAt` (epoch ms) and `clientId` (the ID
  used to authorize this session). `auth.params` echoes your custom `params`.
- `patient`, `encounter`, `scope`, `tokenType`, `idToken`, `needPatientBanner`,
  `smartStyleUrl`, `fhirContext`, `intent` and `tenant` when supplied. Standard
  context names use camelCase. Vendor fields pass through unchanged.
- `fhirUser`: the launching user's FHIR reference from the `fhirUser` or
  `profile` claim. See [Authorization](#authorization) for required scopes.

## Components

`EhrLaunch` runs the launch, shows progress, then renders your app. Both basic
examples derive the client ID from the [launch token](#client-id).

### Vue

#### Basic

```vue
<template>
   <EhrLaunch v-slot="{ handoff: auth }">
      <YourApp :auth="auth" />
   </EhrLaunch>
</template>

<script setup lang="ts">
import { EhrLaunch } from "@fhirstarter/ehr/vue"
</script>
```

#### Advanced

When using named slots, declare the default slot explicitly:

```vue
<template>
   <EhrLaunch :options="options">
      <template #header><img :src="logo" alt="" /></template>
      <template #default="{ handoff: auth }">
         <YourApp :auth="auth" />
      </template>
   </EhrLaunch>
</template>

<script setup lang="ts">
import { EhrLaunch } from "@fhirstarter/ehr/vue"
import logo from "./logo.svg"

const options = { scopes: "openid fhirUser patient/*.rs" }
</script>
```

For a headless launch, call the composable in setup:

```ts
import { useEhrLaunch } from "@fhirstarter/ehr/vue"

const { state, handoff: auth, percent, error, loading } = useEhrLaunch()
```

### React

#### Basic

```tsx
import { EhrLaunch } from "@fhirstarter/ehr/react"

export const App = () => (
   <EhrLaunch>{({ handoff: auth }) => <YourApp auth={auth} />}</EhrLaunch>
)
```

#### Advanced

```tsx
import { EhrLaunch } from "@fhirstarter/ehr/react"
import logo from "./logo.svg"

export const App = () => (
   <EhrLaunch
      options={{ clientId: "my-client-id" }}
      header={<img src={logo} alt="" />}
   >
      {({ handoff: auth }) => <YourApp auth={auth} />}
   </EhrLaunch>
)
```

For a headless launch, call the hook inside a React component:

```tsx
import { useEhrLaunch } from "@fhirstarter/ehr/react"

const { state, handoff: auth, percent, error, loading } = useEhrLaunch()
```

### `EhrLaunch` props

- `options` forwards any `EhrLaunchOptions` to the [launch](#options).
- `completionDelayMs` keeps 100% visible before revealing content (default:
  500 ms).
- `showStatus` shows text below the bar by default (`true`). Set it to `false`
  to hide the text.

| Vue slot | React prop | Content |
| --- | --- | --- |
| `#header` | `header` node | Logo or title above the bar |
| `#label` | `label` node | Custom status text |
| `#error` | `error(err)` render prop | Error display (default: message) |
| `#expired` | `expired` node | Session expiry toast text |

After authorization, the Vue default slot and React `children` render function
receive `{ handoff, state, error }`. Alias `handoff` as `auth` if you prefer.

### Styling

`EhrLaunch` loads the default theme. If you use `LaunchModal` or `useEhrLaunch`
directly, import `@fhirstarter/ehr/style.css` yourself.

Pass class overrides to the components or target the stable `fs-ehr-*` classes
with later or more specific CSS rules. Theme variables include `--fs-ehr-fill`,
`--fs-ehr-surface`, `--fs-ehr-track`, `--fs-ehr-text`, `--fs-ehr-radius` and
`--fs-ehr-backdrop`.

## Coexisting with @fhirstarter/standalone

If you also use [standalone] for app-initiated sign-in, the host must route
each visit **before loading or importing `@fhirstarter/ehr`**, including its
Vue and React components.

1. Route callbacks to the flow that owns them. Standalone claims only its own
   `state` under `fs-sa:`. Send EHR callbacks to the EHR flow.
2. Honor an explicit EHR launch (for example, from Epic) even if a saved
   standalone session exists.
3. Use standalone for direct visits without launch context.

If an EHR launch fails, show the error and let the user choose what to do.
Never start standalone sign-in automatically as a fallback.

Run one flow per view. Keep EHR storage separate from standalone's `fs-sa:`
keys. Do not merge identities, patient context or grants. The packages do not
link accounts automatically.

[standalone]: https://www.npmjs.com/package/@fhirstarter/standalone

## Modes

Use `iframe` to choose how the app opens authorization:

- `iframe: true` (default) opens authorization in a hidden iframe. The
  same-origin callback page must import the library to forward the callback
  URL to the parent for code exchange. This also works inside an embedded app
  if framing policies, sandbox settings and browser cookie rules allow it.
- `iframe: false` redirects the current window instead. This avoids adding a
  frame, but an app embedded in the EHR stays inside its existing frame.

## Options

### Client ID

Set `clientId` for a single registration or provide an async `resolveClientId`
function that receives `{ iss, launch }`. An explicit ID takes precedence.
If neither supplies an ID, the library reads the string `client_id` claim from
a JWT launch token without verifying its signature. Opaque tokens and tokens
without that claim require one of the two options.

### PKCE

PKCE binds the authorization code to a random verifier. The app sends its
SHA-256 challenge (`S256`) during authorization and the verifier at token
exchange. Set `pkce` to control when the library uses it:

- `"required"` (default) stops the launch unless discovery advertises `S256`.
- `"ifSupported"` uses `S256` when advertised and otherwise proceeds without
  PKCE for compatibility with legacy SMART v1 servers.
- `"disabled"` skips PKCE even when the server advertises `S256`.

### Authorization

- `scopes`: SMART v1 or v2 scope string or array. `launch` is always included
  and is the only default scope. Request `openid fhirUser` for `auth.fhirUser`.
- `redirectUri`: defaults to the current origin and path, excluding the query
  string and fragment.
- `params`: extra authorization parameters. Reserved OAuth and SMART keys are
  ignored.

### Progress and iframe settings

- `onProgress` and `onStatus` receive percentage and status updates.
- `authorizeMs` and `exchangeMs` pace progress (defaults: 4000 and 3000 ms).
  They are not request timeouts.
- `authorizeStallMs`: how long to wait after the iframe loads without a
  callback (default: 2500 ms).
- `debug` enables logging and shows the iframe. Use `?debug` for logging only
  or `showIframe` to show the frame without enabling logging.
- `iframeParent` sets the frame container (default: `document.body`). Use
  `iframeClass` and `iframeStyle` to customize the frame.

## License

[Kopimi](LICENSE.md)

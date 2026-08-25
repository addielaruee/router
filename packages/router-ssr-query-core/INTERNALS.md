# Internals of SSR Query Integration

## Purpose

This package connects server-side rendering (SSR) in TanStack Router to a TanStack Query `QueryClient`.

The integration sends the initial Query state with Router dehydration data. It sends render-time queries through a `ReadableStream`.

The React, Solid, and Vue packages call the same core function. This document describes that shared implementation.

## Supported Lifecycle

The supported lifecycle has this order:

1. The application creates a Router and a request-owned `QueryClient`.
2. The application calls `setupCoreRouterSsrQueryIntegration`.
3. Router attaches the server SSR utilities.
4. Router loads the routes.
5. The request handler calls `serverSsr.dehydrate()`.
6. Seroval starts to serialize Router data, Query data, promises, and streams.
7. The framework renders the application.
8. A framework adapter or Router stream transform reports render completion.
9. Router releases the resources for the request.

Supported usage requires integration setup before Router attaches the server SSR utilities. The normal `getRouter()` flow obeys this requirement.

No layer repairs late setup. A late setup call misses the current `onServerSsrAttach` event.

As a result, the integration does not register Query cleanup for that request.

Standard Router and Start handlers call `serverSsr.dehydrate()` one time. The integration does not add a second dehydration guard.

Router rejects a later call after the first call completes. The integration assumes that callers do not make concurrent direct calls.

## Transport Shape

The integration adds one `query` property to the Router dehydration data:

```ts
type DehydratedRouterQueryState = {
  query: {
    client?: QueryDehydratedState
    stream: ReadableStream<Array<DehydratedQuery>>
  }
}
```

The `query` property groups the Query transport data. The `stream` property is always present in data that the client receives.

The `client` property contains the initial Query `DehydratedState`. This state can contain dehydrated queries and mutations.

The integration adds `client` only when the initial Query state contains at least one query. It does not transport a mutation-only state.

Each stream chunk is an array of `DehydratedQuery` objects. A chunk is not a full `QueryDehydratedState` object.

Router serializes the stream and pending promises with Seroval. The browser receives a separate reconstructed `ReadableStream`.

The browser stream has no cancellation channel to the server source. Server request cleanup terminates the server source.

## Server Setup

The server branch saves the original Router dehydration function. The integration calls this original function first.

Then the integration dehydrates the `QueryClient`. Thus, Query writes from the original function can enter the initial Query state.

The integration adds an `onServerSsrAttach` listener. This listener registers Query cleanup before Router loads the routes.

Early redirects and loader errors can stop the request before dehydration. The cleanup listener still clears the request-owned `QueryClient`.

Setup installs `shouldDehydrateQuery: () => true` as a fallback. An existing default Query filter replaces this fallback.

## Initial Dehydration

Initial dehydration uses normal TanStack Query option precedence:

- The explicit `dehydrateOptions.shouldDehydrateQuery` filter
- The current default Query filter
- The TanStack Query default filter.

The integration uses only the first available filter. Initial dehydration does not combine the explicit filter and the default filter.

The initial Query state can contain completed queries and pending queries. A selected pending query can contain an active retryer promise.

`dehydrateQuery` gets this promise from `query.promise`. The promise is absent when the pending query has no active retryer.

The integration records every query hash from the initial Query state. Later cache events do not transport these hashes again.

This behavior is transport deduplication. The integration does not prevent the application or Query from refetching a query.

If a sent hash gets newer server data, the integration does not transport that newer version during the same request.

After the initial Query state exists, the integration creates the Query stream. Then it subscribes before framework rendering starts.

The returned `query.client` contains the complete dehydrated state when at least one initial query exists.

Filters can omit cache entries from this state. Query options and cache configuration are not part of this state.

The stream remains present for render-time queries.

## Stream State

`QueryStreamState` owns these active server resources:

- The stream controller
- The set of sent query hashes
- The function that unsubscribes from the Query cache
- The optional pending-query map.

`streamState` contains one full `QueryStreamState` object or `undefined`. The `undefined` value means that no active Query stream exists.

This type prevents a partial active state. The controller and the unsubscribe function always exist together.

`finalizeQueryStream` sets `streamState` to `undefined`. Then it unsubscribes from the Query cache.

If it receives an error, it puts the stream in an error state. Otherwise, it closes the stream.

A queued microtask finds no active state after finalization. As a result, the microtask does no work.

## Query Selection

The Query cache can emit multiple events for one query. The integration stores one `Query` reference for each hash.

The pending-query map removes duplicate events in one batch. The set of sent query hashes removes duplicate transport across all payloads.

The first cache event can occur before Query installs its promise. The integration ignores events without `event.query.promise`.

A later event contains the promise. The integration then adds the query to the pending-query map.

The stream path does not call `QueryCache.getAll()`. It dehydrates only the stored `Query` references.

This design prevents a full cache scan for each render-time query. The benefit increases with the Query cache size.

## Stream Filters

The stream path requires both of these filters to pass:

- The setup-time Query filter
- The explicit `dehydrateOptions.shouldDehydrateQuery` filter.

A missing filter has the value `true`. This combined behavior differs from the initial Query filter precedence.

The stream path reads `serializeData` and `shouldRedactErrors` when a batch flushes. Explicit integration values override current `QueryClient` defaults.

Later default changes can affect stream serialization and pending-promise error redaction. The setup-time Query filter remains stable.

Query Core uses `shouldRedactErrors` only for a dehydrated pending promise that later rejects. It does not redact an existing `state.error` value.

## Batching

The first eligible event creates the pending-query map. The integration queues one microtask for that map.

More eligible events can occur before the microtask operates. These events enter the same map and the same stream chunk.

The microtask queues dehydration earlier than a timer. It is intended to operate before React resumes related Suspense boundaries.

The React E2E suite examines final server-origin values. It also examines Query payload placement before the Router serialization-end marker.

The tests do not directly measure the order of Query payloads and Suspense HTML. They also do not count browser query-function calls.

`flushPendingQueries` removes the pending-query map first. Then the function dehydrates the stored queries.

A later query settlement can create a new pending-query map. This map produces a later stream chunk.

`flushPendingQueries` sends no chunk when all queries fail the stream filters. Otherwise, it sends one array for the accepted queries.

## Render Completion

The integration registers `finishRendering` with `serverSsr.onRenderFinished`. A framework adapter or Router stream transform reports render completion.

`finishRendering` calls `flushPendingQueries` synchronously. The scheduled microtask is not necessary for this final operation.

Then `finishRendering` removes the Query cache subscription. Finally, it closes the Query stream.

If streamed dehydration fails, the function removes the subscription. Then it puts the stream in an error state.

Render completion does not clear the `QueryClient`. The integration clears it during request cleanup.

Seroval serialization can continue after rendering ends. A transformed streaming response waits for application output and Router serialization.

Built-in string renderers take the HTML that is buffered at render completion. Then they release the request resources.

Thus, string rendering can omit Query output that Seroval produces later. Complete render-time Query transport requires transformed streaming SSR.

## Request Cleanup

Request cleanup sets `cleanedUp` to `true`. Then cleanup removes the Query cache subscription.

Next, cleanup closes the Query stream.

Cleanup does not flush the pending-query map. It discards unflushed data because the request ended.

Finally, cleanup calls `QueryClient.clear()`. This call removes entries from the Query cache and the Mutation cache.

Query removal clears GC timers. It cancels active retryers. It also aborts the query-function signal.

A query function stops only when it obeys that signal. Mutation functions continue after `MutationCache.clear()`.

`MutationCache.clear()` does not destroy mutations. Thus, an explicit finite mutation GC timer can remain scheduled.

The server default mutation GC time is `Infinity`. This default does not schedule a mutation GC timer.

SSR requires a request-owned Router and `QueryClient`. Setup occurs one time for this request-owned pair.

A shared client can mix request data. One cleanup can also clear data from another request.

A reused integrated Router keeps `cleanedUp` set to `true`. Later Query dehydration from that Router returns `undefined`.

Cleanup can occur before the original Router dehydration function completes. An aborted request is one cause of this race.

The integration uses a `finally` block around the original Router dehydration function.

The block clears entries that the original Router dehydration function creates after cleanup.

After cleanup wins this race, the integration returns `undefined`. Router also discards dehydration data after Router cleanup starts.

## Client Hydration

The client branch first awaits the original Router hydration function. Then it restores the initial Query cache synchronously.

Next, the integration gets the stream reader. Then it schedules the first read.

The Router hydration promise does not wait for stream completion.

Router waits for this reader setup. Router does not wait for later stream chunks or transported pending promises.

If the first chunk is buffered, chunk hydration can occur before Router resumes. Otherwise, Router can resume before the chunk arrives.

The reader processes one chunk at a time. It wraps each chunk as `{ queries: value }` for `hydrateQueryClient`.

TanStack Query treats an absent `mutations` property as an empty array. Thus, stream chunks do not contain an empty mutations array.

The reader starts the next read after it hydrates the current chunk. The reader is the only reader for this stream.

The code does not call `releaseLock()` or `cancel()`. The stream and reader become unreachable after the request data becomes unreachable.

If a read or chunk hydration fails, the reader stops. The integration writes `Error reading query stream:` and the error to the console.

## Pending Promise Hydration

A pending query can contain a serialized promise. Query Core first examines that promise for an inline result.

Router reconstructs a native promise. Thus, Router normally reports the promise result asynchronously.

Query Core can use an unresolved promise as `initialPromise` after currentness and cache-state tests pass.

The first fetch attempt uses that transported promise. A rejected promise can enter normal retry behavior.

A later retry can call an available query function.

A pending query without an active retryer has no transported promise. In some cases, the client must call its query function later.

## Query Merge Rules

TanStack Query owns the merge of dehydrated data into the client cache. This integration does not replace those rules.

For an existing query, Query Core requires a strictly newer `dataUpdatedAt` value before it applies dehydrated state.

An inline promise result can use a strictly newer `dehydratedAt` value.

Query Core omits the transported `fetchStatus` during that update. Pending state with inline data can become successful and idle.

A new query first gets `fetchStatus: 'idle'`. An accepted unresolved promise can change `fetchStatus` to `fetching` or `paused`.

The unresolved-promise tests are separate from the state-merge tests. Thus, Query Core can start a retryer without a state merge.

Query Core also merges hydration options. Existing queries keep their current options, metadata, and query type.

New queries receive normal defaults and hydration defaults. Payload query properties have final priority.

Query Core builds transported mutations before queries. It does not merge or deduplicate those mutation entries.

Query Core does not apply `deserializeData` to mutation state. It also does not resume paused mutations.

## Redirect Errors

The integration enables client redirect handling by default. The server branch returns before it installs redirect handlers.

The client branch wraps the global error functions for the Query cache and the Mutation cache. It preserves all other cache configuration.

Redirect handlers operate after Query Core finishes its retry process. They store the current Router location in `error.options._fromLocation`.

Then the integration resolves the redirect. Finally, it calls `router.navigate`.

The redirect path skips the previous cache-level error function. The query or mutation operation still ends with its error.

Query Core does not await the error function for the Query cache. Thus, query redirect navigation continues separately.

Mutation Core awaits the error function for the Mutation cache. Thus, a mutation waits before its error path continues.

`handleRedirects: false` leaves both cache error functions unchanged.

## Error Paths

An error from the original dehydration function propagates to Router. No Query stream exists at that time.

An error during initial Query dehydration also propagates to Router. Router request cleanup then clears the request-owned `QueryClient`.

If stream dehydration fails, the integration puts the stream in an error state. Finalization also removes the Query cache subscription.

An initial hydration error rejects Router hydration. This category includes an original hydration error or an initial Query hydration error.

After the read chain starts, a stream read error only writes a console error. A chunk hydration error has the same behavior.

An accepted pending-promise rejection uses Query retry and cache error behavior. It does not reject completed Router hydration.

Query Core consults `shouldRedactErrors` when a dehydrated pending promise rejects.

Only a return value of `false` keeps the original error. Other return values replace it with `Error('redacted')`.

Hydration of an existing error state does not call a Query or Mutation cache error function.

## Ownership Boundaries

This package owns these resources:

- The Query cache subscription for the render phase
- The set of sent query hashes
- The pending-query map
- The controller for the server Query stream
- The cleanup action for the request-owned `QueryClient`.

Router core owns these resources:

- Seroval serialization of streams and promises
- `ServerSsr` listener dispatch and cleanup idempotence
- Backpressure, cancellation, and lifetime limits for the transformed stream.

TanStack Start or `createRequestHandler` owns the standard request order and request-signal connection.

Framework adapters and the Router stream transform report render completion. The host runtime owns the HTTP connection.

The application owns `QueryClient` creation. SSR requires a new `QueryClient` for each request.

## Assumptions

The implementation depends on these assumptions:

- Setup occurs before server SSR attachment.
- Standard handlers call `serverSsr.dehydrate()` one time.
- Callers do not make concurrent direct dehydration calls.
- User callbacks during initial Query dehydration do not start cleanup synchronously.
- The first transported version of a query hash is sufficient for the request.

These assumptions keep the lifecycle small. The component that defines each lifecycle rule remains responsible for that rule.

## Core Test Coverage

The core unit tests cover these behaviors:

- Explicit serialization and filtering for initial and streamed dehydration
- Explicit deserialization for initial and streamed hydration
- Creation and removal of the Query cache subscription
- Cleanup during asynchronous dehydration
- Same-turn batching without `QueryCache.getAll()`
- A default serializer changed after setup
- A streamed serialization error
- Cleanup during an active render-time query
- Cleanup before dehydration
- Query abortion during cleanup
- Cleanup registration during server SSR attachment.

The unit tests do not directly cover these behaviors:

- Initial pending-promise transport
- Duplicate-hash suppression after transport
- Filter conflicts and `shouldRedactErrors`
- Redirect handling
- Detached client stream errors
- Cleanup from a real HTTP request abort
- Built-in string-render terminal serialization
- Cleanup that starts inside an initial dehydration callback
- Reuse of an integrated Router
- Mutation-only transport and mutation cleanup behavior.

## E2E Coverage

The React Query integration E2E suite covers an awaited loader query and an unawaited loader query.

The suite also covers render-time `useSuspenseQuery`. In its plain `useQuery` case, the browser calls the query function.

The Solid and Vue Query integration suites cover the two loader cases and loader-prefetched `useQuery`.

These suites examine final server-origin or client-origin values. They do not examine the exact Query transport path.

The React query-heavy suite covers nine render-time `useSuspenseQuery` calls. Three queries are immediate, and six queries have delays.

The suite examines server-origin values, browser hydration, and client navigation.

It also finds the `slow-async-3` payload before Router emits the `$_TSR.e()` serialization-end marker.

One emitted script with `.next(` contains all three immediate values. Script buffering can combine more than one Seroval operation.

Thus, this assertion does not prove that the values share one Query stream chunk. The core unit test directly examines array batching.

## Performance Tests

`tests/dehydrate.bench.ts` first compares the output of two dehydration methods. It ignores the variable `dehydratedAt` value.

Then it compares full-cache filtering with direct query-reference dehydration. The cache sizes are 10, 100, 1,000, and 10,000 queries.

`tests/server-lifecycle.bench.ts` measures six synthetic operations:

- Stream creation and closure
- Query cache subscription and removal
- Setup and cleanup before dehydration
- Setup and dehydration for an empty request
- One hundred `setQueryData` writes without the integration
- One hundred `setQueryData` writes with the integration.

The lifecycle benchmark does not call Router loaders. It also does not dehydrate the populated 100-query cache.

These benchmarks report measurements. They do not enforce a performance limit.

## Maintainer Commands

Do the core unit tests from the repository root:

```sh
CI=1 NX_DAEMON=false pnpm nx run @tanstack/router-ssr-query-core:test:unit --outputStyle=stream --skipRemoteCache -- tests/index.test.ts
```

Do the optional GC test without the Nx local cache:

```sh
RUN_SSR_GC_TESTS=1 CI=1 NX_DAEMON=false pnpm nx run @tanstack/router-ssr-query-core:test:unit --outputStyle=stream --skipRemoteCache --skipNxCache -- tests/index.test.ts
```

Do the performance tests:

```sh
CI=1 NX_DAEMON=false pnpm nx run @tanstack/router-ssr-query-core:test:perf --outputStyle=stream --skipRemoteCache
```

Do the E2E tests for the React Query integration:

```sh
CI=1 NX_DAEMON=false pnpm nx run tanstack-react-start-e2e-query-integration:test:e2e --outputStyle=stream --skipRemoteCache
```

Do the E2E tests for the Solid Query integration:

```sh
CI=1 NX_DAEMON=false pnpm nx run tanstack-solid-start-e2e-query-integration:test:e2e --outputStyle=stream --skipRemoteCache
```

Do the E2E tests for the Vue Query integration:

```sh
CI=1 NX_DAEMON=false pnpm nx run tanstack-vue-start-e2e-query-integration:test:e2e --outputStyle=stream --skipRemoteCache
```

Do the E2E tests for the React query-heavy suite:

```sh
CI=1 NX_DAEMON=false pnpm nx run tanstack-react-start-e2e-streaming-ssr:test:e2e --outputStyle=stream --skipRemoteCache -- tests/query-heavy.spec.ts
```

---
name: artifact-cafe-game
description: Publish a new or existing browser game to Artifact Cafe. Add Arcade scores, friend rooms, public rooms, 1v1 matches, or live events. Use for React Artifacts and static games that the creator controls. Do not use for external links or ordinary Cafe reviews.
---

# Add Arcade to a game

## Start with the game

1. Find the entry, build command, end-of-round handler, and state that a move changes. Run the existing game before edits. Keep its controls, saves, and solo mode.
2. For an existing Cafe game, identify its source and existing artifact. Do not create a second artifact. If you only have a public link, ask for authorized source or an editable export. Do not patch another site's files.
3. Add only the requested capability. For a score, change the result handler, not the render loop. For a room, use one shared, serializable turn state. Keep animation, sound, and input local. Keep existing multiplayer if it already works.

## Load the pilot SDK

If the user only wants publication, skip the SDK. Otherwise, download one file from the same Arcade origin as this guide. No npm package, API key, or SDK repository is necessary.

- React Artifact: put `/sdk/game.ts` beside the app entry. Use `import { game } from "./game"`. An app entry is `App.tsx` at the root or in `src/`.
- Static HTML: put `/sdk/game.js` beside the entry page. Use `import { game } from "./game.js"` in a module script. In a classic script, use `const { game } = await import("./game.js")` in an async handler.
- Existing bundler: import the local SDK source in that project. Build with the original command and publish the output. Never edit a generated bundle when source exists.

Start the game from an Arcade playtest link or an approved listing. The normal Cafe review link, a local file, and the editor do not supply a game host. Do not bypass the host or send credentials. Catch failures and keep solo play available.

## Scores

```ts
const displayName = await game.nickname();
await game.scores.submit(displayName, finalScore);
const best = await game.scores.top(10);
```

Call submit once per finished round. Never block a restart on it. Display the returned name as text. A browser ID can change or be forged. Scores are unverified. Do not use real names, private data, prizes, or paid access.

The public leaderboard uses the Arcade profile nickname and a separate browser ID for each game. The game page shows the top ten and your retained best. A new best replaces your previous name and score. A room nickname does not change your profile. Use `game.player()` for the room roster only.

## Friend rooms

Use this for turn games, not continuous motion. Choose who moves next in the game. Ask before joining an invitation.

```ts
const code = await game.rooms.invitation();
const room = code ? await game.rooms.join(code) : await game.rooms.create(2);
let snapshot = room.initial;
// Share room.inviteUrl with the other player, not the regular page URL.
snapshot = await room.read();
snapshot = await room.set(snapshot.revision, nextState);
await room.leave();
```

- Expose Create and Join actions. Use the link fragment or a pasted code. Do not log the link. A room holds two to four guests.
- A snapshot contains `players`, `names`, `started`, `revision`, and `state`. The initial state can be null. Validate each received state. Use one creator for initialization. Reject moves outside the current turn. Do not store private information.
- Send one complete JSON state of at most 1 KiB per turn. Do not send per-frame input. While waiting, read once every few seconds. Stop on exit, unmount, or a hidden tab. Do not overlap requests.
- On a stale write, read again and render the new state. Do not replay the move. On timeout, check the state before another write. On a limit, back off. On room expiry, offer a new room or solo play. Call `leave()` on explicit exit.

## Public rooms and nicknames

Use public rooms for 2 to 4 players who can choose a room in the lobby. Use invitations instead for playtests and private games. Keep the same game loop for both.

1. At startup, read `await game.nickname()` to prefill the player name. Let the player edit it. Call `await game.nickname(name)` before joining to set a name for this game session. Use 1 to 16 characters. Do not use real names. Show `snapshot.names[playerId]` as text.
2. Read `await game.rooms.lobby()` once. On `"create"` or `"join"`, run the public room handler once. On `null`, wait for the player to select a public room. Do not create rooms on page load.
3. In that handler, use `const room = await game.rooms.open(4)`. On Join, Arcade selects the exact room for the first call only. Do not repeat the call on failure. Only call it again when the player requests a new room. If the room is full or closed, offer solo play or call `game.rooms.browse()` from a player click to return to the lobby. A public room has no invitation.
4. Render `room.initial`. Refresh the roster with `await room.read()` every few seconds. The first player is the host. When at least two players are ready, let only the host call `await room.start()`. This closes entry. Check `snapshot.started` on each client. Call `await room.leave()` on exit. The public room closes when the host leaves.

## Quick matches and live events

Only approved listings support quick matches. Playtest links return `disabled` for this operation. Offer friend invitations instead. Start only after the player chooses a match.

For Active Rooms, call `await game.rooms.matchRequested()` once when the game starts in Arcade.
This call lets Arcade show the game's waiting searches on the home page and in the lobby.
If it returns `true`, the player chose **Join** or **Quick Match** in Arcade. Run the existing quick match handler once.
Arcade limits **Join** to an open seat. **Quick Match** can start a waiting room.
On `unavailable`, offer solo play or a new search.
If it returns `false`, wait for a Quick Match click. Keep the invitation flow separate.
For an existing game, update the SDK and add the startup check before the next release.

```ts
const search = new AbortController();
const room = await game.rooms.match(search.signal);
const [first, second] = room.initial.players;
```

Connect the cancel action to `search.abort()`. On `match_timeout`, offer another search or solo play. A search takes up to about 45 seconds. Players must use the same approved version. A match has no invitation.

For a live game, use the same channel in either type of room:

```ts
const live = await room.live(({ player, data }) => {
  // Check the player and validate data before use.
}, onDisconnect);
const queued = live.send({ type: "move", x: 12, y: 6 });
```

On `live_unavailable` or a disconnect, try `room.live()` again on the same membership after a short delay. Limit automatic attempts. Do not create another room. Offer a manual retry or solo play. Send up to 10 small JSON events per second, at most 1 KiB each. A false result means the SDK did not queue the event. Reduce the rate.

A match does not mean both channels are open. The relay sends events only to connected peers. For 1v1, send a ready event on each device after connection. Reply to a ready event with an acknowledgment. Enable the first move only after a ready event or acknowledgment. Validate the sender against `room.initial.players` for a match. Use `room.read()` and `room.set()` for a starting state and recovery. Do not send secrets or trust the peer. On exit, call `await room.leave()`.

On `disabled`, `budget_exhausted`, or `unavailable`, keep solo play available. Do not loop on failures.

## Responsive play

The Arcade player shows latency for live rooms, including games with the previous SDK. Do not add a second ping loop. With the current SDK, read `live.network` locally. It is null before a sample, on an older portal, after a missed probe or after close. `latencyMs` is your round trip to the relay. `jitterMs` is the absolute change from the previous sample. `peerMs` is the longest round trip to a responding player through the relay. The last two values can be null. A lobby value is the room average to the relay, not a prediction for a new player.

1. Apply input on the next local frame. Send a sequence number and the aim or direction on screen. Do not wait for a reply to draw movement.
2. For one pending action, use `const pending = game.prediction()`. Send the number from `pending.predict(preview)` with the move. Draw `pending.current` until the host resolves it. Call `pending.reconcile(ack)` for a confirmed or rejected move. Clear the preview on a failed send, timeout, round change or disconnect. Only the host awards contested items and points.
3. For a remote position, use one `const x = game.motion()` per coordinate and player. After sender and bounds checks, call `x.push(seq, position, velocityPerSecond)`. Read `x.sample()` on each animation frame. It returns null before the first update. It smooths corrections over 120 ms and stops prediction after 200 ms. Use the confirmed position for results. Create new tracks for each round.
4. Test both seats with 100, 300 and 500 ms delays. Check local response, old acknowledgments, final scores, and recovery. Keep movement separate from room reads and writes.

## Rate limits

- Limit score and room requests to 10 per second combined in each game frame. Live events count separately.
- Each network bucket shares 60 score requests and 150 room requests per minute. Send scores only at round end.
- Each network shares 6 room creation slots. One slot returns each minute, up to 6. A match consumes a slot only if it creates a room. Joining does not consume a slot.
- Each listing allows 10 active rooms and 200 new rooms per UTC day. A room lasts up to 30 minutes. A guest expires after 60 seconds of inactivity.
- Each player can make 4 calls per second and 30 per minute in a room. Reads, writes and live grants share this limit. Keep snapshots within 1 KiB.
- Send at most 10 live events per second per sender, each at most 1 KiB of JSON. Drop obsolete events instead of queuing retries.
- Playtests and review requests share a limit of 6 per hour per account and 12 per hour per workspace.

On `rate_limited`, wait at least `error.retryAfter` seconds when present. Otherwise, stop automatic retries and offer a later attempt. After a timeout, read the current state before another write. Keep solo play available.

## Publish and prove

Publish, change visibility, or request a listing only with permission. A prompt that asks you to publish the game and list it on Arcade gives that permission. Do not ask again.

Use the creator's existing Cafe API or MCP connection. No CLI installation is necessary.
Use only the connection for the environment that supplied this guide. For staging, never fall back to production.
If the connection is missing or the destination is unclear, stop and ask the creator to connect the correct account.
Never ask for a key in chat. Keep credentials out of the game, output, and logs.

### Cafe API

Send JSON to `POST /api/v1/operations/{name}` on the configured **Cafe** origin, not the Arcade or game origin.
Use the manager's account authorization through the API client. A workspace agent token cannot request a listing.

1. Call `files.publish` with a fresh UUID as `intentId`, a `title`, and the complete `files` array.
   Use `{"path":"index.html","content":"..."}` for an HTML file or include the source tree with `App.tsx` for React.
   For an update, include the existing `artifactId` and expected `baseVersion`. Never force a replacement.
   On `uploads_needed`, upload the requested files with their checksums. Repeat the identical request after uploads or a lost response.
   On `published`, use `publication.artifactId` and `publication.url`.
2. For a game that already has a public version, skip publication unless the creator requested changes.
   The game must be public without a password. With permission, call `access.share` with `{"artifactId":"…","visibility":"public"}` if necessary.
   If a password or an approval step remains, ask the manager to complete that step in Cafe.
3. Call `arcade.submit` with the listing details below. Use the current artifact ID and accurate creator credit.

### Cafe MCP

Use the manager's connection with the `artifacts` scope. For a new game, use `write_draft` and `publish_version`.
For an existing game, reuse its artifact ID. MCP cannot set public visibility.
If necessary, ask the manager to make the game public without a password in Cafe.
MCP cannot request a listing or a playtest. Use the manager's account API connection for that step.
If only MCP is available, give the manager the listing details and the Arcade `/listings` link. Do not report a submission.

### Listing details

```json
{
  "artifactId": "replace_with_artifact_id",
  "title": "Gemshift",
  "creator": "Artifact Cafe",
  "genre": "Arcade",
  "inputs": ["keyboard", "mouse", "touch"],
  "players": 4,
  "description": "Collect gold and diamonds in three multiplayer rounds.",
  "controls": "Tap, click, or press Space to cast.",
  "permission": true
}
```

Replace the example fields with the actual game details. Genres are Arcade, Action, Adventure, Puzzle, Racing, Simulation, Sports, and Strategy.
On `version_conflict`, check the new version with the creator before another submission.
Return the Cafe link, `status`, and `listingsUrl`. A pending request is not an approval.

For a test before review, add `"playtest": true` to the listing details. Share the private `playUrl` only with the creator and intended testers.
Anyone with the link can play. A replacement version invalidates the old link. The playtest has separate scores and rooms.
Omit `playtest` to request review. Approval applies to one version.

Test solo without the Arcade host. Open the playtest link in two separate browser profiles. Finish a round and read a score. Share a room invitation and make a move in each direction. Check stale revisions and exit.

After review, confirm **Approved** and the live version in **My games**. Search for the game as a guest. Launch it from that result. Test the features you added. For quick matches, test pairing and cancellation. For public rooms, open a room in one profile and select **Join** in another at `/lobby`. Check names, capacity, start, final scores and host exit. Report the build, actual checks, and anything still blocked.

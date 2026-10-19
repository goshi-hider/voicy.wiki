# GroupManager

`net.voicechat.api.group.GroupManager` — `VoiceChatAPI.getGroupManager()`

Player-named groups: a lighter, social layer on top of voice chat distinct from
[`ChannelManager`](ChannelManager.md#interaction-with-groupmanager)'s routing-only
channels. A group has an owner, a public/private flag, a member cap, per-member name
tag colors, and an optional talk-to-group-only mode. Players manage their own group
through the in-game group screen; this interface is the read/write surface for other
mods to observe and drive the same system.

```java
public interface GroupManager {
    int MIN_NAME_LENGTH = 2;
    int MAX_NAME_LENGTH = 16;
    int MIN_PLAYERS = 2;
    int MAX_PLAYERS = 32;
    int COLOR_COUNT = 16;
    int NO_COLOR = -1;

    static boolean isValidGroupName(String name);

    Collection<VoiceGroup> getGroups();
    Optional<VoiceGroup> getGroup(UUID playerId);
    Optional<VoiceGroup> getMyGroup();
    boolean isInGroup(UUID playerId);
    boolean isMyGroupOwner();
    boolean talksToGroupOnly();
    int myNameColor();

    Collection<GroupInvitation> getInvitations();
    Collection<GroupJoinRequest> getJoinRequests();

    boolean createGroup(String name, boolean isPublic, int maxPlayers);
    boolean leaveGroup();
    boolean disbandGroup();
    boolean invite(UUID target);
    boolean kick(UUID target);
    boolean acceptInvite(UUID groupId);
    boolean declineInvite(UUID groupId);
    boolean requestJoin(UUID targetPlayer);
    boolean acceptJoinRequest(UUID requester);
    boolean declineJoinRequest(UUID requester);
    boolean setTalkToGroupOnly(boolean groupOnly);
    boolean setNameColor(int colorIndex);

    interface GroupMember {
        UUID id();
        String name();
        int colorIndex();   // NO_COLOR if the player hasn't picked one
    }

    interface VoiceGroup {
        UUID id();
        String name();
        UUID owner();
        boolean isPublic();
        int maxPlayers();
        Collection<GroupMember> members();
        boolean isFull();
        boolean hasMember(UUID player);
    }

    record GroupInvitation(UUID groupId, String groupName, String inviterName) {}
    record GroupJoinRequest(UUID playerId, String playerName) {}
}
```

## Availability

Like the rest of `VoiceChatAPI`, this only exists where `VoiceChatAPI.getInstance()`
is non-null — currently client-side only (see [VoiceChatAPI](VoiceChatAPI.md#getinstance)).
There's no dedicated-server path to group data through this interface yet. Queries
(`getGroups`, `getGroup`, `getMyGroup`, `talksToGroupOnly`, `myNameColor`, the
invitation/request lists) reflect the **local client's own view** of group state, kept
in sync by the server pushing updates on every change — they are not a live read of
server-authoritative state from a dedicated server's own process. For automation that
needs to run headless (a minigame plugin auto-assigning teams, say), this API isn't
reachable yet; that would need direct access to the mod's internal group state, which
isn't part of the public surface.

## Querying groups

`getGroups()` returns every group the client currently knows about — in practice,
every group that exists, since the directory is broadcast in full. `getGroup(UUID)`
and `isInGroup(UUID)` work for *any* online player, not just the local one — group
membership and colors are public broadcast data. `getMyGroup()`, `isMyGroupOwner()`,
`talksToGroupOnly()`, and `myNameColor()` only ever describe the local player; there's
no way to check another player's talk-to-group-only flag or read their pending
invitations/requests through this API — only the local player's own, via
`getInvitations()` / `getJoinRequests()` (the latter only returns anything if the
local player owns a group with pending requests).

```java
GroupManager groups = api.getGroupManager();
groups.getGroup(someUuid).ifPresent(group ->
        chat("%s is in %s (%d/%d)".formatted(someUuid, group.name(), group.members().size(), group.maxPlayers())));
```

## Mutating calls

`createGroup`, `leaveGroup`, `disbandGroup`, `invite`, `kick`, `acceptInvite`,
`declineInvite`, `requestJoin`, `acceptJoinRequest`, `declineJoinRequest`,
`setTalkToGroupOnly`, and `setNameColor` are all fire-and-forget, same as
[`MuteManager`](MuteManager.md#requestmute--requestunmute): the boolean return value
only reflects whether the request could be sent to the server (`false` typically means
"not currently connected to a server"), not whether the server actually applied it.
The server validates and may reject silently from this API's point of view — a
duplicate name, a full group, kicking a player you don't own, etc. will all come back
as a `true` send with no visible effect beyond whatever in-game chat/toast message the
server sends the *player* directly (not surfaced to this API). If you need to know the
outcome, watch [`onPlayerJoinedGroup`/`onPlayerLeftGroup`](VoiceChatEvents.md#group-events)
or poll `getMyGroup()` / `getGroup(UUID)` after a short delay.

`createGroup` validates `name` against `isValidGroupName` server-side too — use the
static helper to check client-side first and avoid a wasted round trip:

```java
String name = "Red_Team";
if (GroupManager.isValidGroupName(name)) {
    api.getGroupManager().createGroup(name, false, 8);
}
```

Name rules: `MIN_NAME_LENGTH`–`MAX_NAME_LENGTH` characters, `[A-Za-z0-9_-]` only.
`maxPlayers` must be within `MIN_PLAYERS`–`MAX_PLAYERS` inclusive. `setNameColor`
accepts `0`–`COLOR_COUNT - 1` (the 16 standard Minecraft chat colors, by
`Formatting.byColorIndex`) or `NO_COLOR` to clear it.

## Invites vs. join requests

Two separate flows, both ending in membership:

- **Invite** — the group owner calls `invite(target)`; the target accepts with
  `acceptInvite(groupId)` or declines with `declineInvite(groupId)`.
- **Join request** — any player calls `requestJoin(targetPlayer)` naming a member of
  the group they want to join. If that group is public, this joins immediately (no
  approval step — `requestJoin` on a public group is effectively "join"). If private,
  it queues a request the owner resolves with `acceptJoinRequest(requester)` /
  `declineJoinRequest(requester)`.

A player can only be in one group at a time; sending an invite or join request while
already in a group (on either side, depending on the call) is one of the silent
server-side rejections described above.

## Talk-to-group-only

`setTalkToGroupOnly(true)` restricts the local player's own outgoing voice to their
group only, at any distance, overriding normal proximity routing — and overriding
`ChannelManager` channel routing too if they're in one (see
[ChannelManager's note on this](ChannelManager.md#interaction-with-groupmanager)).
This is per-player, not a group-wide setting; each member chooses it independently via
their own `setTalkToGroupOnly` call, so some members of a group can be on normal
proximity voice while others talk group-only.

# NIP-WORKSHEET

Worksheets
----------

`draft` `optional`

## Abstract

This NIP defines `kind:30148`, an addressable event for a **worksheet**: a document made in a
worksheet editor that others can open, copy and change. The worksheet itself is a file on a
[Blossom][b7] server; the event names it by address and SHA-256.

A worksheet is always published together with its description as a learning resource, a
[NIP-AMB][amb] `kind:30142` event at the same address (same pubkey, same `d`). The description
carries what search, licence and credit need; the worksheet event is what an app opens. A kind of
its own lets [NIP-89][89] point apps that can open worksheets at worksheets only, and not at every
learning resource.

## The worksheet event

```jsonc
{
  "kind": 30148,
  "content": "",
  "tags": [
    ["d", "<id of the worksheet>"],
    ["url", "https://<blossom server>/<sha256>"],
    ["x", "<sha256 of the file>"],
    ["m", "application/vnd.edufeed.worksheet+json"],
    ["size", "<bytes>"],
    ["alt", "Arbeitsblatt: Brüche kürzen"]
  ]
}
```

- `url`, `x`, `m`, `size` describe the file as in [NIP-94][94]. `m` is the media type of the
  editor's own format; it tells an app whether it can read the file.
- `alt` ([NIP-31][31]) is for clients that do not know this kind.
- `content` is empty. Title, licence and authorship are **not** repeated here, and no tag points
  to the description: it is always at `30142:<pubkey>:<d>`.

## The description

The `kind:30142` event at `30142:<pubkey>:<d>` is an ordinary NIP-AMB learning resource. It names
the same file as an `encoding` entry (same `contentUrl`, `sha256`, `encodingFormat`), and points
back to the worksheet with the `encoding` companion tag of NIP-AMB:

```json
["a", "30148:<pubkey>:<d>", "<relay>", "encoding"]
```

It carries no `r` tag for the worksheet: where it can be opened is the business of NIP-89, not of
the event.

## Publishing

- Sign both events before sending either; send the worksheet first. A worksheet without its
  description is ignored by readers, so a failure in between leaves nothing readable behind.
- Publishing again under the same `d` replaces both events.
- Withdrawing sends one [NIP-09][09] deletion request naming both events.

## Reading

A worksheet comes from a stranger. Before showing it:

1. Find the description at `30142:<pubkey>:<d>`. Without it, show nothing: there is no licence.
2. Take licence and authors from the description, never from the file.
3. Fetch `url` only if it is an `https://` address, and stop after a size limit.
4. Compute the SHA-256 of the bytes and refuse the file if it differs from `x`.
5. Parse the file strictly, as its format demands. The hash only says the file is the one the
   publisher meant, not that it is harmless.

A link (`naddr`) may name either event; both lead to the same pair.

## Opening it in an app: NIP-89

An app that opens worksheets publishes a [NIP-89][89] handler (`kind:31990`) with `["k", "30148"]`.
A client meeting a `kind:30148`, or a `kind:30142` with an `encoding` companion of kind `30148`,
offers these handlers. Handler events can come from anyone: clients SHOULD take them from
recommendations ([NIP-89][89] `kind:31989`) of people the user follows, or from authors they trust,
not from an open `#k` query alone.

## Finding worksheets

On any relay: `{ "kinds": [30148] }`, then the description at the same address of each.

On a relay that filters by AMB tags (see NIP-AMB), search goes through the descriptions, as for
any learning resource:

```json
{ "kinds": [30142], "#encoding:encodingFormat": ["application/vnd.edufeed.worksheet+json"] }
```

[amb]: AMB.md
[b7]: B7.md
[89]: 89.md
[94]: 94.md
[31]: 31.md
[09]: 09.md

# ChessFax

Correspondence chess through a small relay at https://chessfax.com. Two players each take as long
as the Time Control allows over each Move. There are no accounts and no names. Every finished Game
is published, with no names, in a public log that anyone can verify.

| Repository | What it is |
|---|---|
| [relay](https://github.com/chessfax/relay) | The relay: a Cloudflare Worker that carries Games between two Seats and publishes the Public Log, and the page at chessfax.com. AGPL-3.0-or-later. |
| [protocol](https://github.com/chessfax/protocol) | The protocol every client and the relay follow, with the test vectors they must pass. MIT. |

Clients:

- Chess for the Light Phone III: https://github.com/yarosz/light-chess (Puzzles, the computer, and
  Play online through ChessFax).
- Any client that passes the vectors in chessfax/protocol can play.

What ChessFax does with what it receives, IP addresses included, is in the relay's
[privacy statement](https://github.com/chessfax/relay/blob/main/docs/privacy.md).

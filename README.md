# Red Flag - card list

`cards.json` is the card list for the VRChat party game **Red Flag** (Party Games world).
The world downloads it at start from GitHub Pages:

`https://garret27.github.io/redflag-cards/cards.json`

It is published by the card editor web page; edit cards there rather than by hand.

Format:

```json
{
  "format": 1,
  "updated": "2026-12-11T12:00:00Z",
  "prompts": [ { "text": "Your new roommate...", "rating": "mild" } ],
  "white":   [ { "text": "Owns a Shiba Inu", "rating": "mild" } ],
  "red":     [ { "text": "Clips their toenails at the dinner table", "size": 2, "rating": "spicy" } ]
}
```

- `rating`: `mild` or `spicy` (the lobby's Content setting picks which are dealt).
- `size` (red flags only): 1 small, 2 big, 3 catastrophic.
- `"off": true` keeps a card in the list without dealing it.

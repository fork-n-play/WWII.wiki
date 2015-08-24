# WWII

## Pages

### `login`

- Remove `player.token` from localStorage
  - (is better to clear localStorage?)
- Wait for non null token to be submitted, put in localStorage and goto `index` (help to generate one)

### `side`

- Read *WWII-player* pull requests on `side` branch
  - (show map situation)
- Wait for non null color to be choose, put in localStorage and goto `index`

### `index`

- Check logged: if `player.token` exist in localStorage, auth and continue, otherwise goto `login`
- Check units:
- Check color: if `player.color` exist in localStorage, otherwise goto `side`
- Check position: 

## Data

### `master`

- `name.txt` player name

### `color`

- `color.json` player color 



Playing [[Lists]] of notes like `[:c3, :e3, :g3]` is useful...

## chord

The `chord` function is even better. Try this:

```ruby
live_loop :chords do
  play chord(:c3, :major)
  sleep 1
end
```

If you start typing `chord(:e3,` (or whatever starting note you like) a drop-down of possible chords will appear.

How many possibilities? Too many to list here!

## Demo composition

Why not compose a chord progression:

```ruby
live_loop :chord_progression do
  use_bpm 120
  use_synth :square
  play chord(:d4, :minor), attack: 2, release: 2
  sleep 4
  play chord(:bf3, :major), attack: 2, release: 2
  sleep 4
  play chord(:f4, :major), attack: 2, release: 2
  sleep 4
  play chord(:c4, :major), attack: 2, release: 2
  sleep 4
end
```

## What Next?

+ [[Scales]] are very similar: try those out too
+ Combine the `chord` function with [[Choose]] randomisation to build up a great synth part.
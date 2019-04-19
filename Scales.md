Playing [[Lists]] of notes like `[:c3, :e3, :g3]` is useful...

...particularly when we use [[play_pattern]] and `play_pattern_timed`

## scale

The `scale` function is even more useful. Try this:

```ruby
play_pattern scale(:f4, :major)
```

A bit slow! `play_pattern_timed` works even better:

```ruby
play_pattern_timed scale(:f4, :major)], 0.25
```

You don't need to use square brackets, unlike when you write your own list (see [[play_pattern]]).

## What scales can I choose?

If you begin typing `scale(:f4,` (or whatever starting note you like) a long drop-down of possibilities will appear.

## num_octaves option

The option `num_octaves` is very useful: it makes the scale play over more octaves.

```ruby
live_loop :long_scale do
  play_pattern_timed scale(:d3, :marva, num_octaves: 3), 0.125, release: 0.1
end
```

## What next?

+ [[Chords]] are very similar: try those out too
+ Combine the `scale` function with [[Choose]] randomisation to build up a great synth part.
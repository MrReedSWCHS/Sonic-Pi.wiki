There are a few ways we can use randomness in Sonic Pi.

## Using `rrand`

`rrand` stands for Ranged Random. You tell it two numbers and it generates a random number in between them.

```ruby
live_loop :random do
  print rrand(1, 5)
  sleep 0.5
end
```

( `print` shows the output on the log in Sonic Pi. Try it!)

You can use `rrand` to play random notes:

```ruby
live_loop :random_notes do
  play rrand(50, 90)
  sleep 0.5
end
```

## Using `rrand_i`

In `rrand_i` the `i` stands for integer, which means a whole number (no decimals).

Whole numbers are useful when you `play` notes since they will sound like normal notes (*semitones*) rather than fractions in between notes (*microtones*).

Compare this to the previous `live_loop` above:

```ruby
live_loop :random_semitones do
  play rrand_i(50, 90)
  sleep 0.5
end
```

## Choose

Try [[Choose]] for even more ways to make random choices.

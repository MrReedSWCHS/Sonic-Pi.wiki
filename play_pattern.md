The `play_pattern` function plays a list of notes with `sleep 1` between each note.

For example, instead of writing this...

```ruby
play 50
sleep 1
play 52
sleep 1
play 60
sleep 1
play 62
sleep 1
```
...we can simplify it by putting the list of notes in some square brackets:

```ruby
play_pattern [50, 52, 60, 62]
```

## Change the sleep

`sleep 1` might be too long. The `play_pattern_timed` function lets us change the value of `sleep`.

It works like this: `play_pattern_timed [NOTES], [SLEEP NUMBER]`

For example:

```ruby
play_pattern_timed [50, 52, 60, 62], [0.25]
```

## Change the sleep even more

We can even tell `play_pattern_timed` a list of different `sleep` times:

```ruby
play_pattern_timed [50, 52, 60, 62], [0.25, 0.5, 0.5, 0.25]
```

Look how much space we have saved!

```ruby
play 50
sleep 0.25
play 52
sleep 0.5
play 60
sleep 0.5
play 62
sleep 0.25
```

## What Next?

Try `play_pattern_timed` with [[Chords]] or [[Scales]]
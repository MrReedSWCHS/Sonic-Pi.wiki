A very common thing to do is to choose an item randomly from a list of known items. For example, I may want to play one note from the following: 60, 65 or 72. 

A very common thing to do is to choose an item randomly from a list of known items. Firstly, I need to list those items in square brackets, for example: `[60, 65, 72]`

I can randomly choose one of these items like this: `choose([60,65,75])`. Note that `choose()` requires another pair of brackets.

You might use this in a `live_loop`...

```ruby
live_loop :random do
  play choose([60, 65, 72])
  sleep 1
end 
```

## .choose

You can also call `.choose` on a list like this: `play [60, 65, 72].choose`

This is a bit more efficient:

```ruby
live_loop :random do
  play [60, 65, 72].choose
  sleep 1
end 
```

## scale

Either way, this is particularly effective with a long list of possibilities.

I could type out a long list myself, but an even better way is to make Sonic Pi do it for me using [[scale]]. Read more about [[scale]] to see how it works, but here is an example using `.choose`.

```ruby
live_loop :scales do
  play scale(:e3, :major, num_octaves:3).choose, release: 0.2
  sleep 0.125
end
```

In a `live_loop` like this you can quickly change the starting note and scale type and immediately change the whole sound world.
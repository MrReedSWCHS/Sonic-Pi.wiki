A very common thing to do is to choose an item randomly from a list of known items. For example, I may want to play one note from the following: 60, 65 or 72. 

A very common thing to do is to choose an item randomly from a list of known items. Firstly, I need to list those items in square brackets, for example:

```ruby
[60, 65, 72]
```

Next, Sonic pi can randomly choose one of these items by passing them to `choose()`:

```ruby
live_loop :random do
  play choose ([60, 65, 72])
  sleep 1
end 
```

##.choose

You can also call `.choose` on a list like this: `play [60, 65, 72].choose`
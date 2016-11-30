## Changing the sound

If you type `use_synth` then press spacebar a list of possible synths will appear.

```ruby
use_synth :fm
play 70
```

These synths will make `play` sound different, and there are lots to try.

## Options

Each `play` or `sample` command has lots of options.

Type `play 62,` including the comma. Then press space and a list of options will appear. Try this code:

```ruby
play 62, amp: 0.2
sleep 1
play 62, amp: 1.5
```

What does `amp:` change?

## Release

We can change how long notes last by using the `release` option like this:

```ruby
play 62, release: 0.5
sleep 1
play 62, release: 10
```

In this example the first note is very short and the second note is very long.
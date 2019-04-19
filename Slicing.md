You don't need to play the whole sample. What if you only wanted a short section of it?

## start: and end: options

Use `start:` and `end:` options where 0 is the beginning of the sample and 1 is the end.

For example:

```ruby
live_loop :slicing_drums do
  sample :loop_amen, start: 0, finish: 0.5
  sleep 4
end
```

## Sleep the right length: a bit of maths

Depending on your BPM `sleep 4` is probably the wrong length if you don't want any silence in between (maybe you do, maybe you don't: you  should use your ears).

1. The length from Position 0 to Position 0.5 is 0.5
    + e.g. the finish time - start time
    + 0.5 - 0 = 0.5
2. Sonic Pi should thus sleep 0.5 times the length of :loop_amen
3. The length of :loop_amen is `sample_duration :loop_amen`
4. Half the length of loop_amen is `(sample_duration :loop_amen)*0.5` (You need to use brackets so that the *0.5 works on the right value

```ruby
live_loop :slicing_drums do
  sample :loop_amen, start: 0, finish: 0.5
  sleep (sample_duration :loop_amen)*0.5
end
```

## Using variables

The length of the sample remaining is the finish time - start time.

If you use two variables `s` and `f` then you only need to write the numbers once:

```ruby
live_loop :slicing_drums do
  s = 0
  f = 0.5
  sample :loop_amen, start: s, finish: f
  sleep (sample_duration :loop_amen)*(f - s)
end
```

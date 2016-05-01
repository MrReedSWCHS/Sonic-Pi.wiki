Ever find a sample is too slow? Use the `rate:` option.

1 is the default rate.

``` ruby
sample :loop_mika, rate: 1.5
```

`sample_duration` responds to rate options too, so you can loop correctly:

``` ruby
live_loop :drums do
  sample :loop_amen, rate: 0.8
  sleep sample_duration :loop_amen, rate: 0.8
end
```

##Pitch

You might have noticed that when you change the `rate:` the pitch changes. You could try using `rate:` with samples that have notes in them.

In this code the rate, and pitch, will change randomly between 0.8, 1 and 1.5

``` ruby
live_loop :guitar do
  sample :guit_e_fifths, rate: [0.8, 1, 1.5].choose
  sleep 4
end
```

##.choose

Read [[Choose]] for more on how to use this.

0.4.0 brought a change to the `.exec` command, which will require you to update how you call `.exec`

You can now pass `.exec` an `event` to emit `stdout` on.

In 0.3.x, you called:
```
gunter.exec(taskname, vars, callback);
```

You now need to call:
```
gunter.exec(taskname, event, vars, callback);
```

`event` should be a string that corresponds to a listener you've set up.  If you're not interesting in setting up a per task event listener, just pass `null` to `event`, and continue to listen for `'stdout'` events.
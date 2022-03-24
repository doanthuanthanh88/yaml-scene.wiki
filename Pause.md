
## Pause <a name="Pause"></a>
Program will be paused and wait user input  

```yaml
- Pause:
    title: It keeps playing when user enter OR after 1 second, user not enter then it keeps playing
    timeout: 1s

- Pause: 2s       # Sleep 2 seconds then it keeps playing

- Pause:
    title: Sleep 3 seconds then it keeps playing
    time: 3s

- Pause:          # It will be paused until user enter
```


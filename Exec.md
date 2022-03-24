
## Exec <a name="Exec"></a>
Execute external command  

```yaml
- Exec:
    title: Show yarn global directories
    args:
      - yarn
      - global
      - dir
    var:                                  # Get log content or exit code
      logContent: ${_.messages}
      exitCode: ${_.code}
```


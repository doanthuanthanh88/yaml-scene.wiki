
## Script/Sh <a name="Script/Sh"></a>
Embed shell script into scene  

```yaml
- Vars:
    name: 'thanh'

### Short
- Script/Sh: |
    echo '${name}'
    yarn global dir

### Full
- Script/Sh:
    title: My command               # Job title
    bin: sh                         # Path to executor
    mode: 777                       # chmod 
    content: |                      # Content script
      echo ${_.tempFile}
      echo ${name}
      echo $1
      echo $2

- Script/Sh:
    title: My command
    args:                           # Custom run script
      - sh                          # Executor
      - ${_.tempFile}               # Temp script file which includes content script and is removed after done
    content: |                      # Content script
      echo ${_.tempFile}
      echo ${name}
      echo $1
      echo $2
```


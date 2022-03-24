
## Script/Js <a name="Script/Js"></a>
Embed javascript code into scene  

```yaml
- Vars:
    name: 10

- Script/Js: |
    console.log('oldValue', name)
    _.proxy.setVar('newName', name + 10)

- Echo: New value ${newName}
```


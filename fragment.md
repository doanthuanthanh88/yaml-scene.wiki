
## !fragment <a name="!fragment"></a>
Load scenes from another file into current file  

```yaml
- Group: 
    steps:
      - !fragment ./examples/scene_1.yaml
      - Echo: Loaded scene 1 successfully

      - !fragment ./examples/scene_2.yaml
      - Echo: Loaded scene 2 successfully
```


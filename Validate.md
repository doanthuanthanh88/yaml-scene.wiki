
## Validate <a name="Validate"></a>
Validate data in running progress  
Currently only support chai `https://www.chaijs.com`  

```yaml
- Validate:
    title: Validate number
    chai: ${expect(10).to.equal(200)}
- Validate:
    title: Test response
    chai: ${expect(userInfo).to.have.property('display_name')}
```


# User's Database
```javascript
class Users{
    userId:'';
    wxId:'';
    name:'';
    pass:'';
    currentFlowers:[];
    ownedFlowers:[];
    sentFlowers:[];
}
class Flowers{
    id:'';
    name:'';
    currentOwner:'';//user-id
    ownerList:[];//user-id
    status:'';
    progress:'';
    words:[['content', ['time','userId']],['hi', '2017...']];
}
```

### Notes
##### userId
- if id < 0, he/she will be a debug user
- id = 0 : Peolpe Afar
##### pass
it is optional
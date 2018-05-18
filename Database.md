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
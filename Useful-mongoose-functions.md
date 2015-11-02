How to add to a mongoose model.  
$(denotes mongodb function)  
$push  - adds to array
$addToSet - same as $push but wont add duplicates   
$pull - deletes from array

Example 

```javascript
  groups.put('/:gid', function(request, response, next) {
    var uid = request.params.uid;
    var groupToAdd = request.params.gid;
    User.findByIdAndUpdate(uid,{$addToSet: {"subscribedTo":groupToAdd}}, function(err, user) {
      if (err) {
        return util.err(err, response);
      }else{
        response.send(user);
      }
    });
  });
```
 
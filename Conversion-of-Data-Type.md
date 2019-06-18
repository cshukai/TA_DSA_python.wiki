# String
## D1L3-Functions_Solution Cell 4 
### issue:
special character will break the following code :

`def firstfunc(username):
    print("Hey", username + '!')
    print(username + ',' ,"how are you doing?")`

### solution

`def firstfunc(username):
    print("Hey", str(username) + '!')
    print(str(username) + ',' ,"how are you doing?")`
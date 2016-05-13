Welcome to the users-boilerplate wiki!
learning curve while developing users-boilerplate

### 1.login by `{{> atForm}}`
>```
//.meteor/packages
#accounts-base
#accounts-ui
accounts-password
useraccounts:bootstrap
#useraccounts:iron-routing
#alanning:roles
twbs:bootstrap                 
```

### 2.`event`, `instance`
>```
// snippet 1
Template.logout.events({
  'click .logout'(){
    Meteor.logout();
  },
});
// snippet 2
Template.logout.events({
  'click .logout'(event, instance){
    Meteor.logout();
  },
});
// snippet 1 == snippet 2
```
### 3.Examples:
```
//Simple server-side validation.
Accounts.onCreateUser(function(options,user){
  if (options.password.length < 6 && options.password.length != 0) {
    throw new Meteor.Error();
  } else if (options.password.length == 0) {
    throw new Meteor.Error();
  } else {
    user.password = options.password;
  }
});
```
### 4. `console.log` errors
```
//
main.js:12Uncaught TypeError: Accounts.onCreateUser is not a function
```
### 5.Logout button does not work any more
```
// /client/main.js, if the following is added
Accounts.createUser(function(options, user) {
    var userNumber = Meteor.users.find({}).count();
    console.log(useNumber);
    if (!userNumber){
      Meteor.call('userComment');
      Roles.addUsersToRoles(Meteor.user._id, ['admin']);
      }
});
//then, the following code block will not run. Logout button does not work any more.
Template.logout.events({
  'click button' (event, instance){
    Meteor.logout();
    console.log('click logout');
  },
});
```
### 6. `Accounts.onLogin`|`user`
```
// put `Accounts.onLogin` in /server/main.js NOT /client/main.js
// check console.log at your terminal NOT your browser
Accounts.onLogin(function(user){ ////ESMAScript 5 variant
//Accounts.onLogin((user) => { //ESMAScript 6 variant
  console.log('--- onLogin ---');
  console.log(user);
  var userNumber = Meteor.users.find().count();
  console.log('userNumber = ', userNumber);
  if (userNumber === 1) {
    console.log('The first signup user is admin by default');
    Roles.addUsersToRoles(user.user._id, ['admin']);
  }
  // Every user has role of 'user' by default
  Roles.addUsersToRoles(user.user._id, ['user']);
});
//refresh
// terminal window
--- onLogin ---
I20160513-10:36:07.929(8)? { type: 'password',
I20160513-10:36:07.931(8)?   allowed: true,
I20160513-10:36:07.931(8)?   methodName: 'login',
I20160513-10:36:07.932(8)?   methodArguments: [ { user: [Object], password: [Object] } ],
I20160513-10:36:07.932(8)?   user:
I20160513-10:36:07.932(8)?    { _id: 'wzkPs3CWvnZ7H8Wsr',
I20160513-10:36:07.933(8)?      createdAt: Tue May 10 2016 22:12:50 GMT+0800 (China Standard Time),
I20160513-10:36:07.933(8)?      services: { password: [Object], resume: [Object] },
I20160513-10:36:07.933(8)?      emails: [ [Object] ] },
I20160513-10:36:07.933(8)?   connection:
I20160513-10:36:07.933(8)?    { id: 'MRYjivMgjcsoPxS9x',
I20160513-10:36:07.934(8)?      close: [Function: close],
I20160513-10:36:07.934(8)?      onClose: [Function: onClose],
I20160513-10:36:07.934(8)?      clientAddress: '127.0.0.1',
I20160513-10:36:07.934(8)?      httpHeaders:
I20160513-10:36:07.935(8)?       { 'x-forwarded-for': '127.0.0.1',
I20160513-10:36:07.935(8)?         host: '127.0.0.1:3000',
I20160513-10:36:07.936(8)?         'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2691.0 Safari/537.36',
I20160513-10:36:07.936(8)?         'accept-language': 'zh-CN,zh;q=0.8,en-US;q=0.6,en;q=0.4' } } }
I20160513-10:36:07.936(8)? userNumber =  2
```
### 7. `Accounts.onCreateUser`| `options`|`user`
```
// /server/main.js
Accounts.onCreateUser((options, user) => {
  console.log('--- onCreateUser ---');
  console.log(options);
  console.log(user);
  console.log(user._id);
  // return user;
    var userNumber = Meteor.users.find({}).count();
    console.log(useNumber);
    if (!userNumber){
      Meteor.call('userComment');
      Roles.addUsersToRoles(Meteor.user._id, ['admin']);
      }
});
// refresh
// terminal window
--- onCreateUser ---
I20160513-10:42:45.848(8)? { email: 'test3@qq.com',
I20160513-10:42:45.849(8)?   password:
I20160513-10:42:45.849(8)?    { digest: 'ef456c09e16baab42dc32d5952dbde9fdd86d6343af5d9e46f09628116597546',
I20160513-10:42:45.850(8)?      algorithm: 'sha-256' } }
I20160513-10:42:45.850(8)? { createdAt: Fri May 13 2016 10:42:45 GMT+0800 (China Standard Time),
I20160513-10:42:45.850(8)?   _id: 'eZDZhmbZRjcfHnmK5',
I20160513-10:42:45.850(8)?   services: { password: { bcrypt: '$2a$10$Qu2SkLyg75MuRMZWr/0PQO6JPUfe8CUCryMa9MGyXsBXiG.M7Qo7S' } },
I20160513-10:42:45.851(8)?   emails: [ { address: 'test3@qq.com', verified: false } ] }
I20160513-10:42:46.070(8)? eZDZhmbZRjcfHnmK5
```
### 8. `user.user.xxxx`
```
// /server/main.js
Accounts.onLogin(function(user){
  console.log('--- onLogin ---');
  console.log(user);
  console.log('user.user._id: ', user.user._id);
    console.log('user.user.createdAt:', user.user.createdAt);
    console.log('user.user.username:', user.user.username);
  var userNumber = Meteor.users.find().count();
  console.log('userNumber = ', userNumber);
  if (userNumber === 1) {
    console.log('The first signup user is admin by default');
    Roles.addUsersToRoles(user.user._id, ['admin']);
  }
  // Every user has role of 'user' by default
  Roles.addUsersToRoles(user.user._id, ['user']);
});
//refresh, server restarted
// terminal
=> Meteor server restarted
I20160513-13:21:31.114(8)? --- onLogin ---
I20160513-13:21:31.123(8)? { type: 'resume',
I20160513-13:21:31.124(8)?   allowed: true,
I20160513-13:21:31.124(8)?   methodName: 'login',
I20160513-13:21:31.125(8)?   methodArguments: [ { resume: 'NBo-xpzi8UWc7nTINji8IbhP3tGeMX0o5LEpqM_6qVb' } ],
I20160513-13:21:31.125(8)?   user:
I20160513-13:21:31.125(8)?    { _id: '4jGoqbkKs7EXzRHQk',
I20160513-13:21:31.125(8)?      createdAt: Mon May 09 2016 18:12:13 GMT+0800 (China Standard Time),
I20160513-13:21:31.135(8)?      services: { password: [Object], resume: [Object] },
I20160513-13:21:31.135(8)?      username: 'test1',
I20160513-13:21:31.135(8)?      emails: [ [Object] ],
I20160513-13:21:31.136(8)?      roles: [ 'admin', 'user' ] },
I20160513-13:21:31.136(8)?   connection:
I20160513-13:21:31.137(8)?    { id: 'i9sb3mxgcw25yQCTL',
I20160513-13:21:31.137(8)?      close: [Function: close],
I20160513-13:21:31.137(8)?      onClose: [Function: onClose],
I20160513-13:21:31.138(8)?      clientAddress: '127.0.0.1',
I20160513-13:21:31.138(8)?      httpHeaders:
I20160513-13:21:31.138(8)?       { 'x-forwarded-for': '127.0.0.1',
I20160513-13:21:31.139(8)?         host: '127.0.0.1:4000',
I20160513-13:21:31.139(8)?         'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2691.0 Safari/537.36',
I20160513-13:21:31.139(8)?         'accept-language': 'zh-CN,zh;q=0.8,en-US;q=0.6,en;q=0.4' } } }
I20160513-13:21:31.212(8)? user.user._id:  4jGoqbkKs7EXzRHQk
I20160513-13:21:31.212(8)? user.user.createdAt: Mon May 09 2016 18:12:13 GMT+0800 (China Standard Time)
I20160513-13:21:31.213(8)? user.user.username: test1
I20160513-13:21:31.213(8)? userNumber =  3
```
后台，在代码的上下文中 使用`user.user.xxx` 与 在前台,浏览器，F12， console.log中使用 `Meteor.user().XXX`区别与联系
```
//后台 console.log(user.user.xxx);
user:
I20160513-13:21:31.125(8)?    { _id: '4jGoqbkKs7EXzRHQk',
I20160513-13:21:31.125(8)?      createdAt: Mon May 09 2016 18:12:13 GMT+0800 (China Standard Time),
I20160513-13:21:31.135(8)?      services: { password: [Object], resume: [Object] },
I20160513-13:21:31.135(8)?      username: 'test1',
I20160513-13:21:31.135(8)?      emails: [ [Object] ],
I20160513-13:21:31.136(8)?      roles: [ 'admin', 'user' ] },
//前台，浏览器,console.log(Meteor.user().xxx)
Object {_id: "4jGoqbkKs7EXzRHQk", emails: Array[1], username: "test1", roles: Array[2]}
_id
:
"4jGoqbkKs7EXzRHQk"
emails
:
Array[1]
roles
:
Array[2]
username
:
"test1"
__proto__
:
Object
``` 
### 8. 
```
// /server/main.js
Meteor.users.update({_id: "ToNcnsEdZN5Ww82p3"}, { $inc: {roles: "admin1"} });
console.log("Meteor.users.update, roles -admin1: ", Meteor.user("ToNcnsEdZN5Ww82p3").roles);
// refresh, server restarted
I20160513-20:37:31.917(8)? Exception in onLogin callback: MongoError: Cannot increment with non-numeric argument: {roles: "admin1"}
// { $inc : { fieldName: fieldValue } }  - fieldValue must be a number.
/////////////////
// /server/main.js
Meteor.users.update({_id: "ToNcnsEdZN5Ww82p3"}, { $addToSet: {roles: "admin1"} });
console.log("Meteor.users.update, roles -admin1: ", Meteor.user("ToNcnsEdZN5Ww82p3").roles);
// refresh, server restarted
I20160513-20:42:20.291(8)? Exception in onLogin callback: MongoError: Cannot apply $addToSet to a non-array field. Field named 'roles' has a non-array type String in the document _id: "ToNcnsEdZN5Ww82p3"
```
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
### 6. 
```
// put `Accounts.onLogin` in /server/main.js NOT /client/main.js
// check console.log at your terminal NOT your browser
Accounts.onLogin(function(user){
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
```
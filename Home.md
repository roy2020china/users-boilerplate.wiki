Welcome to the users-boilerplate wiki!
learning curve while developing users-boilerplate

<ol>
<li>login by {{> atForm}}</li>
>
```
//.meteor/packages
#accounts-base
#accounts-ui
accounts-password
useraccounts:bootstrap
#useraccounts:iron-routing
#alanning:roles
twbs:bootstrap                 
```

<li>`event`, `instance`</li>
```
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
<li></li>
```

```
<li></li>
```

```
<li></li>
```

```
</ol>
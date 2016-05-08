* [Router script](https://github.com/Mcfloy/Master-Yies/blob/master/lib/Router.js)
* [Client script](https://github.com/Mcfloy/Master-Yies/blob/master/client/teamAdviser/teamAdviser.js)
* [Server script](https://github.com/Mcfloy/Master-Yies/blob/master/server/methods.js)

### Router Side
```javascript
action: function () {
  Session.set('team-region', undefined);
  Session.set('team-error', undefined);
  Session.set('team-length', 0);
  for (let i = 0; i <= 5; i++) {
    Session.set(`summoner${i}`, undefined);
    Session.set(`summoner${i}-name`, undefined);
  }
  this.render('teamAdviser');
}
```
We set Session variables to undefined (or 0) to be sure to not have already defined variables.

```javascript
waitOn: function () {
  return Meteor.subscribe('champions');
}
```
We need champion's informations from the DB.


### Client Side
```javascript
Template.teamAdviser.onRendered(function () {
 [...]
});
```
This function is called when the page is ready, it's a similar way to see this as `(function (){ };)();` in pure javascript (But with the first way, it's only called for this template)
#### Global functions
```javascript
addRole = function (result, tag, lane) {
  let selectedChampions = Champions.find({"tags.0": tag}).fetch();
  let finalResult = result.filter(function (a) {
    for (let c of selectedChampions) {
      if (c.id === a.championId)
        return true;
    }
    return false;
  });
  if (finalResult.length > 1)
    roles.push([lane, [Champions.findOne({id: finalResult[0].championId}), Champions.findOne({id: finalResult[1].championId}) ] ] );
  lockedRoles = {"Top": 0, "Jungler": 0, "Mid": 0, "ADC": 0, "Support": 0};
};
```
`addRole` is a global function that will search the two best champions for a specific lane (and also the role)
`selectedChampions` are the champions from the DB that have a specific value in their tags
`finalResult` is the correspondence of the DB's champions and the summoner's champions.
Then if we have at least 2 two champions for this lane, we add it into a cache variable named `roles` that will contains every lanes available by the algorithm for a summoner.
And if reinitialize the `lockedRoles` variable (It's useful if you delete a summoner and re-add another one after)

```javascript
getRoles = function (summoner, position) {
};
```
This global function is the core of the algorithm, but is different from the summoner.js one.
On the summoner page, the algorithm will return ONE perfect lane (maybe perfect is too much, but it's a global comprehension)
On the team adviser page, the algorithm will return a lot of lanes (at least 2-3 lanes), because maybe two summoners are mid laners, but the meta won't agree. So the algorithm have to propose a lot of roles/lanes for every summoner.
It's quiet funny to see that on the summoner page, the more you play every lanes, the more the algorithm will suck ; And on the team adviser, if you play just a lane, well the algorithm will have a lot of problem. (In fact it's very dangerous to add people that don't play a lot games with mastery system.

I know it's bad, but i won't explain how works the team adviser algorithm as it's very similar to the summoner's one, and as it's already commented on the main steps.

But if you really need help, just give an issue so that i can answer you.

```javascript
removeRole = function (summoner, position) {
  Session.set(`summoner${position}-id`, undefined);
  Session.set(`summoner${position}-name`, undefined);
  Session.set(`summoner${position}`, undefined);
  let counter = Session.get('team-length');
  Session.set('team-length', counter - 1);
};
```
removeRole is a global function that will remove all Session variables about a summoner and decrements the number of summoners.

#### Events
```javascript
'click .add-summoner': function (event) {
  [...]
}
```
This function will add the summoner to the team adviser, but we need to check a lot of issues (like not found summoner, already in the team, riot servers problem, etc...)

```javascript
$('.error-team').text('');
$('.error-team').fadeOut();
```
Hiding the error message, to not create confusion to the user if he failed and he tried to re-add someone

```javascript
if (summoner.length !== 0) {
    let isInList = false;
    for (let i = 1; i < 6; i++) {
      let summonerName = Session.get(`summoner${i}-name`);
      if (summonerName !== undefined && summonerName.toLowerCase() === summoner.toLowerCase()) {
        isInList = true;
        break;
      }
    }
    if (isInList === false) {
      [...]
    } else {
      $('.error-team').text("You already added this summoner");
      $('.error-team').fadeIn();
    }
  }
}
```
Here's checking the summoner in the team, and inside the `if (isInList === false)` we have the following code:

```javascript
Meteor.call('searchSummoner', summoner, region, function (error, result) {
  if (error) {
    $('.error-team').text(error.reason);
    $('.error-team').fadeIn();
  } else {
    $('.error-team').text('');
    $('.error-team').fadeOut();
    event.currentTarget.style.display = "none";
    event.currentTarget.previousSibling.setAttribute("class", "locked");
    event.currentTarget.previousSibling.disabled = true;
    event.currentTarget.nextSibling.style.display = "inline-block";
    let summoner = result[Object.keys(result)[0]];
    Session.set(`summoner${position}-name`, summoner.name);
    getRoles(summoner.id, position);
    if (position < 5) {
      position++;
      let nextInput = $(`.manage-summoners input[data-position=${ position }]`);
      if (nextInput.val().length === 0) {
        nextInput.attr('disabled', false);
        nextInput.next().attr('disabled', false);
        nextInput.focus();
      }
    }
  }
});
```
We search if the summoner exists in the LoL's API :
* It's correct, then we lock the current input (as you lock your champion) and hide the add button and show the remove button. We get the different lanes of the summoner (with the `getRoles` function), and we also unlock the next input and focus on it if the current input is not the last one
* It's a trap, and then we just show the error message.

```javascript
'click .remove-summoner': function (event) {
  event.preventDefault();
  let summoner = event.currentTarget.previousSibling.previousSibling.value,
      position = event.currentTarget.previousSibling.previousSibling.dataset.position;
  removeRole(summoner, position);
  event.currentTarget.style.display = "none";
  event.currentTarget.previousSibling.previousSibling.disabled = false;
  event.currentTarget.previousSibling.previousSibling.removeAttribute('class');
  event.currentTarget.previousSibling.previousSibling.value = "";
  event.currentTarget.previousSibling.style.display = "inline-block";
}
```
We call the `removeRole` function to remove the summoner, and by navigating the DOM we unlock the input, with no value in it and with an add button. 

```javascript
'submit .select-team-region': function (event) {
  event.preventDefault();
  Session.set('team-region', event.currentTarget.teamRegion.value);
  $('.step-1').slideUp("slow");
  $('.step-2').fadeIn("slow");
}
```
As we need to know the region of every summoners, it's the first step of the team adviser, and we ask the user to select a region, once it's done we save the value into a Session variable and we show the second step

#### Helpers
Every helper is commented so i don't have to explain every lane. As i said : If you need help to understand the code => Issue.

### Server Side (copy/paste from the Summoner's profile wiki page)
```javascript
import { Meteor } from 'meteor/meteor'
import { HTTP } from 'meteor/http'
Future = Npm.require('fibers/future');
```
We import important modules of Meteor and add Future

```javascript
Meteor.methods({
 [...]
});
```
`Meteor.methods` is an array of server function that we create. The client need to use `Meteor.call()' to ask one of those functions.

```javascript
searchSummoner: function (name, region) {
  var future = new Future();
  HTTP.get(`https://${region.toLowerCase()}.api.pvp.net/api/lol/${region}/v1.4/summoner/by-name/${name}?api_key=${api_key}`, {}, function (error, result) {
    if (result.statusCode === 404)
      future.throw(new Meteor.Error("search-summoner-404", "Summoner Not Found"));
    else if (result.statusCode === 500)
      future.throw(new Meteor.Error("search-summoner-500", "Something bad happened on Riot Servers :("));
    else
      future.return(result.data);
  });
  try {
    return future.wait();
  }
  catch (e) {
    throw new Meteor.Error('search-summoner', e.reason);
  }
}
```
For searching a summoner, we send a HTTP request to the LoL API and ask if he knows someone with a summoner's name given.
As there's errors, we need to check the statusCode to see what's wrong. If there's no problem we return the result.

Future is here to help me returning correctly what i want, because there's an asynchronous function into a synchronous function, so i need to say to this asynchronous function to wait, but it's not that easy. Future will permits to wait the response of the asynchronous function and, even if it's an error, send it back to the client.

```javascript
summonerProfile: function (id, region) {
  try {
    var result = HTTP.get(`https://${region.toLowerCase()}.api.pvp.net/api/lol/${region}/v1.4/summoner/${id}?api_key=${api_key}`, {});
    return result.data[Object.keys(result.data)[0]];
  }
  catch (e) {
    throw new Meteor.Error(e);
  }
}
```
This function send back some informations about the summoner, and if he can't send just a Meteor Error. I know that `Object.keys(result.data)[0]` is not a common situation to use this, but it's just to access to the first node of the response.

```javascript
summonerChampionsMasteries: function (id, region) {
  var platforms = {"BR": "BR", "EUNE": "EUN1", "EUW": "EUW1", "JP": "JP1", "KR": "KR", "LAN": "LA1", "LAS": "LA2", "NA": "NA1", "OCE": "OC1", "RU": "RU", "TR": "TR1"};
  try {
    var result = HTTP.get(`https://${region}.api.pvp.net/championmastery/location/${platforms[region]}/player/${id}/champions?api_key=${api_key}`, {});
    return result.data;
  }
  catch (e) {
    throw new Meteor.Error(e.reason);
  }
}
```
This function will return summoner's champions with mastery points.
To get the platform, i just use a simple object with key and value.
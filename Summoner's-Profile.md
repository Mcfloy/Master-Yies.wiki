* [Router script](https://github.com/Mcfloy/Master-Yies/blob/master/lib/Router.js)
* [Client script](https://github.com/Mcfloy/Master-Yies/blob/master/client/summoner/summoner.js)
* [Server script](https://github.com/Mcfloy/Master-Yies/blob/master/server/methods.js)

### Router Side
```javascript
onBeforeAction: function () {
  try {
    Meteor.call('summonerChampionsMasteries', this.params.id, this.params.region, function (error, result) {
      Session.set('summoner-champions', result);
    });
    Meteor.call('summonerProfile', this.params.id, this.params.region, function (error, result) {
      if (error) {
        Router.go('/');
      } else {
        Session.set('summoner-profile', result);
        Session.set('summoner-name', result.name);
        document.title = result.name + " - Master Yies";
      }
    });
  }
  catch (e) {
    console.log(e.reason);
  }
  Session.set('graph', false);
  Session.set('sort-by', "levels");
  Session.set('smart-role-ready', false);
  this.next();
}
```
Before rendering our page, we need to get some informations from the summoner, we take then the summoner name and the champions that are in his mastery page on the LoL launcher.
For that, we call two Meteor methods, and we store the result in Sessions. Because Sessions are reactive, Future plugin is not needed anymore.
If the ID is not correct, we just redirect the user into the home page.
We also init Sessions or reset them to their initial value
```javascript
action: function () {
  $('.select-region').val(this.params.region);
  this.render('summoner');
}
```
Once we're reading, we render the page, and we set the select to the current region, as the user will try to put another summoner name into the search field, it's more easy for him.
```javascript
waitOn: function () {
  return Meteor.subscribe('champions');
}
```
At first, we ask to get the champions list (from the database), and while we don't have it, we wait.
Note : We use a database with champions just to reduce the waiting delay and to make the page loads faster. There's no redistribution of the official LoL database.
### Client Side
#### Initialization step
```javascript
Template.summoner.onCreated(function () {
  [...]
});
```
To initiate some variables, we use the `onCreated` Meteor function, called when you access to the summoner profile.
Into it, we have Reactive Var (used as global variables) :
* `this.arrayChamp` is an array to avoid duplicates champions. (Because a champion could have multiple tags, the total points wouldn't be correct if we count twice the same value)
* `this.tags` will contains the basic data of roles, with mastery points and the number of champions. (The number of champions is not unique, as a Tank Mage will increment the Tank AND the Mage counter)
`this.arrayGlobalPercentages` and `this.arrayEffectiveness` are two array that will contains specific data about roles. And you may question why i didn't put those into the tags variable, because i need to sort them, and Javascript don't duplicate variables, but just save a reference. When you sort a variable that is a reference of another, you sort the last one, and it's not what i wanted)

```javascript
this.autorun(function () {
 [...]
});
```
This function acts like a reactive function (because it depends on the value of a Session variable, when this one changes, the function will be recall).
Instead of using `Tracker.Autorun`, i use a similar function from Meteor just for a template, to don't overload the others pages and make the Reactive Vars accessible into it. (We need to use `Tags` variable to show charts)
It's not very useful to explain the chart code in this page, i made some comments in the code.

### Server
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
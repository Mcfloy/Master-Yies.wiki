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
At first, we ask to get the champions list (from the dabase), and while we don't have it, we wait.
### Client Side
#### Global Variables
```javascript
tags = [
  {"name": "Assassin", "points": 0, "champions": 0},
  {"name": "Fighter", "points": 0, "champions": 0},
  {"name": "Mage", "points": 0, "champions": 0},
  {"name": "Support", "points": 0, "champions": 0},
  {"name": "Tank", "points": 0, "champions": 0},
  {"name": "Marksman", "points": 0, "champions": 0}
],
k = 0,
summonerTotalPoints = 0,
arrayChamp = [],
arrayGlobalPercentages = [
  {"name": "Assassin", "percentage_global": 0},
  {"name": "Fighter", "percentage_global": 0},
  {"name": "Mage", "percentage_global": 0},
  {"name": "Support", "percentage_global": 0},
  {"name": "Tank", "percentage_global": 0},
  {"name": "Marksman", "percentage_global": 0}
],
arrayEffectiveness = [
  {"name": "Assassin", "effectiveness": 0},
  {"name": "Fighter", "effectiveness": 0},
  {"name": "Mage", "effectiveness": 0},
  {"name": "Support", "effectiveness": 0},
  {"name": "Tank", "effectiveness": 0},
  {"name": "Marksman", "effectiveness": 0}
];
```
It's not a conventional way to set global variables in Meteor, but it's a way to set global variables in Javascript, and it works.
* `tags` is the main array that list the points and champions for each role.
* `k` is an increment variable (used to show the charts)
* `arrayChamp`
* `arrayGlobalPercentages` and `arrayEffectiveness`
### Server
* Getting summoner's name
* Getting summoner's champions
* Analyzing data
* Determining the lane
* Showing some charts, champions and table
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
#### Getting Id

### Server
* Getting summoner's name
* Getting summoner's champions
* Analyzing data
* Determining the lane
* Showing some charts, champions and table
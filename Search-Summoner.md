* [Router Script](https://github.com/Mcfloy/Master-Yies/blob/master/lib/Router.js)
* [Client Script](https://github.com/Mcfloy/Master-Yies/blob/master/client/mainTemplate/mainTemplate.js)
* [Server Script](https://github.com/Mcfloy/Master-Yies/blob/master/server/methods.js)

### Client Side
When you search a summoner, the submit event is triggered, and a function is called.

```javascript
event.preventDefault();
```
We avoid refreshing the page.

```javascript
let summoner = event.currentTarget.summoner.value,
    region = event.currentTarget.region.value;
```
We put values into local variables (ES2016)

```javascript
event.currentTarget.summoner.disabled = true;
event.currentTarget.region.disabled = true;
event.currentTarget.submit.disabled = true;
event.currentTarget.submit.value = "Searching";
$('.error').fadeOut();
```
We disable the form, to prevent spam and we hide the error message (if there was one previously)

```javascript
Meteor.call('searchSummoner', summoner, region, function (error, result) {
  if (error) {
    event.currentTarget.summoner.disabled = false;
    event.currentTarget.region.disabled = false;
    event.currentTarget.submit.disabled = false;
    event.currentTarget.submit.value = "🔎";
    $('.error').text(error.reason);
    $('.error').fadeIn();
  } else {
    location.href = `/${region}/summoner/${result[Object.keys(result)[0]].id}`;
  }
});
```
We call a Meteor Method with as parameter the summoner name and the region, it will return us an error (because the API didn't found the summoner) or an summonerId, that will be used to have the data.
If we get an error, we show it.
If we get an ID, we move the user to another page.

### Server Side
```javascript
import { Meteor } from 'meteor/meteor'
import { HTTP } from 'meteor/http'
Future = Npm.require('fibers/future');
```
Importing basic things, and the Future plugin, that permits to make synchronous function on Meteor.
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
This Meteor Method takes two parameters: `name` and `region`. From those parameters, we call the API to get informations about the summoner.
As the API returns error code, we check every code and throw a Meteor Error to the client in function of the situation.
If we don't have error, we just return the data.
Future permits to wait the result of asynchronous function.
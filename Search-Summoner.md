Client side script is [here](https://github.com/Mcfloy/Master-Yies/blob/master/client/mainTemplate/mainTemplate.js), Server side is [here](https://github.com/Mcfloy/Master-Yies/blob/master/server/methods.js)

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
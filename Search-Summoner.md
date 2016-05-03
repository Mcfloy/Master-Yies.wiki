Client side script is [here](https://github.com/Mcfloy/Master-Yies/blob/master/client/mainTemplate/mainTemplate.js), Server side is [here](https://github.com/Mcfloy/Master-Yies/blob/master/server/methods.js)

### Client Side
When you search a summoner, the submit event is triggered, and a function is called.

`event.preventDefault();`
 will avoid refreshing the page

`let summoner = event.currentTarget.summoner.value,
        region = event.currentTarget.region.value;`

We put values into local variables (ES2016)

<code>
event.currentTarget.summoner.disabled = true;
event.currentTarget.region.disabled = true;
event.currentTarget.submit.disabled = true;
event.currentTarget.submit.value = "Searching";
</code>
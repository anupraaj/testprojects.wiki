# Problem Statement:

PSTakeCare has a huge dataset of hospitals. Each hospital can have its own "open timing". Open timings can be one of these
*  24*7
*  24*7 except Weekends
*  24*7 except Sunday or a particular day
*  Two or more slots per day (e.g. [9:30 AM to 12:30 PM] and [2:00 PM to 6:00 PM])
*  Two or more slots per day except weekends or some days

```js 
Sample input1:
"timing":{"sun":[],"mon":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"tue":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"wed":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"thu":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"fri":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"sat":[]}

Sample output1:
"10:30 AM to 2:00 PM, 6:30 PM to 11:00 PM except Sunday and Saturday"
```

```js 
Sample input1:
"timing":{"sun":[],"mon":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"tue":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"wed":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"thu":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"fri":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"sat":[]}

Sample output1:
"10:30 AM to 2:00 PM, 6:30 PM to 11:00 PM except Sunday and Saturday"
```

```js 
Sample input1:
"timing":{"sun":[],"mon":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"tue":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"wed":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"thu":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"fri":[{"from":1030,"to":1400},{"from":1830,"to":2300}],"sat":[]}

Sample output1:
"10:30 AM to 2:00 PM, 6:30 PM to 11:00 PM except Sunday and Saturday"
```

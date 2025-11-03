# coalition-frontend-challenge
const username="coalition";
const password="skills-test";
const credentials=btoa('${username}:{password}');
fetch("https://fedskillstest.coalitiontechnologies.workers.dev",{
  headers:{
    "Authorization":'Basic ${credentials}',
    "Accept":"application/json"
  }
});

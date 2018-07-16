There might come a time where you'd like to track a certain value. Whether it's a variable (dynamically set, or part of a CSV file) or a property, you just want to be able to see it in Grafana or Kibana (or any other visualizer you're using).

Well you'll be happy to know that it is possible to achieve with the ElasticSearch Backend Listener. The steps are simple:

1. Go to your listener's configuration panel
2. Add a row
3. Give it a significant name (that doesn't start with "es.")
4. Assign it the value
5. Enjoy 😄 !

This way, your value will be sent for each metric sent to the ElasticSearch engine.
Here's a sample value, this would send the current iteration:

<img width="946" alt="screen shot 2018-07-16 at 8 26 47 am" src="https://user-images.githubusercontent.com/6709533/42758756-89dbc922-88d2-11e8-98bf-0be0687a7584.png">
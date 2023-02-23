[See this article](http://www.compciv.org/recipes/cli/jq-for-parsing-json/) for a very good explanation

1. To read a particular parameter, for example to read the filename value in test.json `cat test.json | jq '.filename'`

2. To get a list of keys `jq 'keys[]' test.json`

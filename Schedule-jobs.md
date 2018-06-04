Heroku provides [Scheduler](https://devcenter.heroku.com/articles/scheduler), a non-free service which can run specific jobs when desired. 

Since we are looking for a free alternative, [Easycron](https://www.easycron.com/) has been considered: this allows to visit a specific url when desired. The problem is that a simple url allows to write a message _from_ a bot, but not to it, so there is no way to use this.

Heroku also provides a type of service dedicated to timing: `clock` ([reference](https://devcenter.heroku.com/articles/scheduled-jobs-custom-clock-processes)). If this service is like the others, it consumes time and cannot be turned on with a free account (just one dyno).
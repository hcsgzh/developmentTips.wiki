### Introduction
I use to `console.log` anywhere in my Node.js project. Eventually, I have a problem when I want to stop `console.log`. Back that time, the only approach for me is to common all `console.log` out. I think that is stupid. Then I came out a few ideas to fix the stupid approach.

## A global variable for controlling the `console.log`

It looks like below.
```
debug_mode==='development'&&console.log('test time ');
```

The debug_mode will be imported from an environment variable, `DEBUG`.
This is the stupid approach. But it does the job.
However, I want something more elegant.

## A debug module instead of `console.log`

This is the [debug module](https://github.com/visionmedia/debug).
With the debug module, my code looks like this.

```
const debug = require('debug')('test:auth');
debug.log = console.log.bind(console);

...

debug(test 001 ');
```

The result looks pretty in the VS Code terminal. I like that. However, in the Chrome DevTools Console, it looks not very good. In terms of the label and time. But the most thing I don't like it because it doesn't show me where the log is from. In the Chrome DevTools Console, there will be the information of the console.log from to how in the right of the line. And it helps me navigate the problem. Also, the Chrome DevTools Console let me debug node.js project very well. So I want to use the Chrome DevTools Console for debugging my project.

## A method inspired by debug module

Though the debug module is not fit for my purpose, I still like the idea of how to use an environment variable to filter the log in node.js project. The Env variable, DEBUG, you can set multiple keywords to it. For example.

```
DEBUG=test:log,test:auth,test:login
```

You can separate the keywords by a comma. If you want all your logs, you can use a wildcard, `*`. For example.
```
DEBUG=test*
```
This will print out all of your logs.

Thus, I write a function to parse and check the Env variable, DEBUG, to determine whether or not to print out the logs.

With this method, my log can filter by keywords from Env variable, DEBUG. And in the Chrome DevTools Console, there still is the information of where the log from. I am happy with that.

Then I am thinking how to make it looks pretty like debug module did in VS Code terminal. In Chrome Devtools Console, if you console.log will style. That will apply in the Chrome Devtools Console.

So I end up with this code pattern.

```
const debug_label = 'testt:rauth';
const debug_label_color = 'color: #ff9100';


isDebug(debug_label)&&console.log('%c'+debug_label, debug_label_color,'test logout');
```

## SVG Animation Notes
## Background
When I was using SVG animation icon in React, I wanted to have an update icon which can keep running as an animation update icon and could be paused by clicking on it then rerunning when clicking on it again.
To make the update icon, I want to use SVG indefinite animation and control it by clicking on it.

## SVG
There are good materials for learning SVG.

[SVG introduce](https://css-tricks.com/guide-svg-animations-smil/)

[SVG blog](https://greensock.com/svg-tips/)

[SVG control functions](http://www.svgopen.org/2008/presentations/70-Tricks_of_Javascript_and_declarative_animation/index.html)

```js
// a will be the ref of an animation element
a.beginElement()
```

```js
// this is the effortless way to control an indifinate svg animation
svgroot.unpauseAnimations()
svgroot.pauseAnimations()
```

[SVG with react](https://divdev.io/animating-SVG/)

## SVG loading

[Loding 1](https://codepen.io/nikhil8krishnan/pen/rVoXJa)

[Loding 2](https://codepen.io/aurer/pen/jEGbA?editors=1000)
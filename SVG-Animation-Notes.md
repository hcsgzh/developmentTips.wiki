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

## The difference between Chrome and Firefox
I have a component which is an animation of an svg. When clicking on it, the animation will pause or re-start. But it works on Chrome but not on Firefox.

> The SMIL specification says that durations cannot start with a leading decimal point. Firefox implements the specification as written, Chrome does not. Converting from dur=".75s" to dur="0.75s" will fix it in a cross-browser fashion.

[Animated SVG does not work in Firefox, works in Chrome](https://stackoverflow.com/questions/44850876/animated-svg-does-not-work-in-firefox-works-in-chrome)

This post inspired me. And I wonder that maybe the `pauseAnimations` are different in both browsers. So I use `document.getElementById('').pauseAimations()` to test the component in both browsers. The result is working in Chrome but not in Firefox. That's OK. That is what I expected.

Next, I check the [svg documentation](https://svgwg.org/specs/animations/#InterfaceSVGSVGElement). 
It shows below.
> When pauseAnimations() is called, the following steps are run:

>     If the current ‘svg’ element is not the outermost svg element, then return.
>     Pause the timeline that controls SVG animations for the SVG document fragment that the ‘svg’ element is in.

> outermost svg element

>     The furthest ‘svg’ ancestor element that remains in the current SVG document fragment.

Then I check my component, which is wrapped by two svg elements.

```
<svg id="svg001">
  <svg id="svg002">
  <svg>
</svg>
```

At that moment, I use the svg002 element to call `pauseAnimations()`, that is working on Chrome but not on Firefox.
I then use `document.getElementById("").pauseAnimations()` to test in both browsers. In Chrome, it works with svg002 element. On the another hand, it works with svg001 element in Firefox.

Now I can see the problem. There are two ideas coming up. 

First, without changing my component, just using pauseAnimations() in both svg elements, svg001 and svg002. However, it shows an error when I use svg001.pauseAnimations() in Chrome. 

The second solution is to change my component and make is just in one svg element. And that works fine.
```
<div >
    <svg ></svg>
</div>
```
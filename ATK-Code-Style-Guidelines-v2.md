_An overview of rules adopted for the ATK library in SC3_

Table of Contents
=================

* [Table of Contents](#table-of-contents)
  * [Overview](#overview)
    * [Whitespace](#whitespace)
    * [Operators](#operators)
    * [Commas](#commas)
    * [arg/var keyword](#argvar-keyword)
    * [Flow control \- <strong>UNDECIDED</strong>](#flow-control---undecided)
    * [fork and defer](#fork-and-defer)
    * [multi\-test comparisons](#multi-test-comparisons)
    * [Instance methods in the local context \- <strong>UNDECIDED</strong>](#Instance-methods-in-the-local-context---undecided)
    * [Coordinate and transform arguments \- <strong>UNDECIDED</strong>](#Coordinate-and-transform-arguments---undecided)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)


## Guidelines Overview
- The [SuperCollider Style Guidelines](https://github.com/supercollider/supercollider/wiki/Code-style-guidelines) are followed.
- The ATK generally prefers _Receiver-verbose_.
- Except for [flow control](#flow-control), for which _Functional-verbose_ style is preferred. 
  - Notable exceptions are [`do`](#do-collect) and [`collect`](#do-collect), for which _Receiver-verbose_ is also preferred.
- Explicit expression is preferred over terse "Syntax Shortcut" code.
- Deviations from the guidelines should be minimized, though local context may dictate that another style is decidedly more legible. For example one-line flow control.


## Style Hierarchy
Styles can be broken down into two differentiating characteristics:
#### 1) Notation
- *Receiver Notation* (Generally preferred)
```supercollider
3.series(4, 10)
```
- *Functional Notation* (Preferred for flow control)
```supercollider
series(3, 4, 10)
```
#### 2) Verbosity
- *Verbose* (Generally preferred)
```supercollider
if(k.isNumber, {		// includes parenthesis, compact, no space after 'if'
	"This is true!".postln
}, {				// comma-separated cases
	"This is false!".postln
});
```
- *Sparse* ("modern", not preferred)
```supercollider
if (k.isNumber) {		// spaces separate statements
	"This is true!".postln 
} {
	"This is false!".postln
};
```


## Flow control
_Functional-verbose_ style is preferred for flow control. Flow control intervenes in the sequential execution of code—where execution might be forked, skipped, looped, etc. Some examples include [`if`](#if), [`switch`](#switch), [`case`](#case), [`while`](#while), [`fork`](#fork-defer), [`defer`](#fork-defer), `for`, `forBy`, `block`.

Notable *exceptions* include [`do`](#do-collect) and [`collect`](#do-collect), for which _Receiver-verbose_ style is preferred.

### `if`
```supercollider
// if - true only
k.isNumber.if({
	"okok".postln;
	35 - 24
});

// if - true and false cases
k.isNumber.if({
	"oh yes".postln;
	35
}, {
	"oh no".postln;
	-1
});

// if - very short, no else
k.isNumber.if({ "okok".postln });

// if - very short, with else
x = k.isNumber.if({ 35 }, { -1 });
```

### `switch`
```supercollider
result = switch(a,
	\one, { 1 },	// one-line function stays on same line [UND]
	\two, {	2 },
	\three, {	// multi-line function
		"picked three - functional style".postln;
		2
	},
	{ "default" }	// default case on it's own line
);

// switch - very short
x = a.switch(13, { 1 }, 24, { -1 });
```
### `case`
```supercollider
result = case(
	{ a == \one } { 1 }		// one-line function stays on same line
	{ a == \two } {
		"picked two".postln;
		2
	}
	{ a == \three } { 3 }
	{ "default" }
);
```

### `while`
```supercollider
(
var i = 0;
while({ i < 12 }, {  // start function on same line (coincides with defer/fork above)
	i.postln;
	i = i + 1;
});
"done".postln;
)
```

### `do`, `collect`
```supercollider
// multi-line
(
12.do({ |elem, i|
	var myVar;

	myVar = elem.squared;
	elem.postln;
	myVar.postln;
})
)

// short, single line
squares = 12.collect({ |elem| elem.squared });
```

### `fork`, `defer`
```supercollider
// fork/defer - multi-line, no second arg specified
fork({
	callMyAsyncProcess();
	"giving the process some breathing room".postln;
	1.5.wait;
	okKeepMoving();
});

// multi-line, no second arg specified
// may be clearer in some cases
defer(
	{			// ... to start function on following line
		a = 45 / 23;
		"okok".postln;
		myButton.state = 2;
	}
);

// defer/fork - multi-line second arg specified
fork({				// start function on same line
	a = 45 / 23;
	"okok".postln;
	35
},
AppClock			// second arg on own line
);

// Functional-verbose
// defer/fork - multi-line second arg specified
// may be clearer in some cases...
fork(
	{			// ... to start function on following line
		a = 45 / 23;
		"okok".postln;
		
	},
	AppClock
);

// a short one-liner
defer({ mySlider.value_(0.7) }, 2);

// exception: receiver notation ok on one line
{ mySlider.value_(0.7) }.defer(2);
```

### Whitespace, operators, parentheses
- **Tabs** are used, not spaces. Tab length is set to 4 spaces.
- Spaces should surround operators, including caparison operators.
    - `if(a != 45, { a = a + 6 })`
  - **Exceptions** include _fractions_ and _common quantities_:
    - `1/2`, `pi/2`, `(3/2).sqrt`, `3.sqrt/2`, etc.
- Spaces always follow commas.
  - `[1, 3, 9]`
- Spaces are used to pad curly brackets, but not parentheses.
  - `fork({ 2.wait; "ok go!".postln })`
- A **newline** is place at the end of every file.

### `arg`, `var` keywords
- Use `|pipes|` instead of the `arg` keyword.
- `var` keyword is always under first function line.
  - An empty line following the var declarations can increase readability.


### multi-test comparisons
- `&&` and `||` are preferred over keywords `and:` and `or:`.
- Multiple tests should be enclosed in their own parentheses.
```supercollider
if((test > 4) && (test2.isNil), { 
	"yes".postln
}, { 
	"no".postln
});
```
- **Exception**: when efficiency is a concern, the comparison keywords should be used, with the second test enclosed in curly braces.

```supercollider
if((test1 > 4) and: { test2.isNil }, { 
	"yes".postln
}, { 
	"no".postln
});
```

### Instance methods in the local context
Within an instance method, use the keyword `this` to explicitly refer to instance variables.

```supercollider
MyClass {
    var instVar;

    instanceMethod { |arg|
        this.instVar = arg 
    }
}
```

### Coordinate and transform arguments
- Use `theta` and `phi` for _azimuth_ and _elevation_ angles, and `radius` for radial arguments.
```supercollider
HoaEncodeDirection.ar(in, theta, phi, radius, order)
```

- For a transform with a single angular argument, use `angle`.
```supercollider
HoaRotate.ar(in, angle, order)
```

- For a transform with multiple angular arguments, use names indicating roles.
```supercollider
HoaYPR.ar(in, yaw, pitch, roll, order)
HoaNFCtrl.ar(in, encRadius, decRadius, order)
```

## Miscellaneous Guidelines

#### `.new()`
- `Object.new()` is preferred to `Object()`. Though in areas of dense object instantiation, `Object()` may be preferred (e.g. UI elements).

#### Element Access
- `array[i]` is preferred to `array.at(i)`.

#### Comment spacing
- Align nearby comments and offset from the code.
```supercollider
^(beamShape == nil).if({
	instance.initBasic			// (\basic, \amp)
}, {
	instance.initBeam(beamShape, nil)	// (beamShape, \amp)
})
```
- 
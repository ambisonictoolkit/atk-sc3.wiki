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
_Functional-verbose_ style is preferred for flow control. Flow control intervenes in the sequential execution of code—where execution might be forked, skipped, looped, etc. Some examples include `if`, `switch`, `case`, `while`, `defer`, `fork`, `for`, `forBy`, `block`.

Notable *exceptions* include `do`, and `collect`, for which _Receiver-verbose_ style is preferred.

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
	{ "default" }	// default case
);

// switch - very short
x = a.switch(13, { 1 }, 24, { -1 });
```
### `case`
```supercollider
result = case(
	{ a == \one } { 1 }		// one-line function stays on same line [UND]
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
fork({					// start function on same line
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

// exception receiver notation ok on one line
{ mySlider.value_(0.7) }.defer(2);
```


### Whitespace, EOF
- **Tabs** are used, not spaces. Tab length is set to 4 spaces.
- A **newline** is place at the end of every file.

### Operators

##### Spaces should surround operators, including caparison operators.
*Exceptions* include _fractions_ and _common quantities_: `1/2`, `pi/2`, `(3/2).sqrt`, `3.sqrt/2`, etc.

### Commas
##### Spaces always follow commas.

### arg/var keyword

##### Use `|pipes|` instead of the `arg` keyword.

##### [UNDECIDED] `var` keyword always under first function line, followed by empty line?

### Flow control - **UNDECIDED**

#### `if` statements

##### "Receiver Notation" is preferred over "Functional Notation":
```supercollider
(test > 4).if({ true }, { false });
```

##### Use only open curly brackets '`{`' when the `if` has no `else` case, or when there is no trailing method call:
```supercollider
(test > 4).if{ true };		// no else case

(test > 4).if({			// if/else case
	"yes".postln
}, { 
	"no".postln
});

(test > 4).if({			// trailing method call
	[1, 2, 3] 
}).flop;
```

##### If it's clearer not to use receiver notation...
put a space between `if` and its statement, and use curly braces to enclose the cases, not parentheses:

```supercollider
if (test > 4) { 
	"yes".postln
} {			// space between case braces
	"no".postln
};
```

#### `switch` statements
```supercollider
a = 5;
a.switch(
	4, { 
		"four" 
	},
	5, { 
		"five" 
	},
	{ 
		"default" 
	}
)
```

#### `case` statements
##### Place the case, with enclosing brackets, on its own line.
```supercollider

pn = case
{ pn.colonIndices.size == 0 } {
	Atk.getMatrixExtensionSubPath(this.set, this.type) +/+ pn;
}
{ pn.colonIndices.size > 0 } {
	Atk.getMatrixExtensionSubPath(this.set, this.type) +/+ pn;
}
{ 
	/* default case */ 
}
```
### `fork` and `defer`
##### follow `fork` with curly braces only
... unless you need to specify the clock explicitly, in which case, use functional notation with a parenthesis.

```supercollider
// default clock
fork {
	/* do something */
	1.wait;
	/* do something else*/
};

// clock specified
fork({
	/* do something */
	1.wait;
	/* do something else*/
}, AppClock);
```

### multi-test comparisons
Taken from SC's style recommendations.

##### Use the `and:` keyword (and related keywords) instead of `&&`, and enclose the second test in curly brackets. 
This is more efficient.
```supercollider
(test > 4 and: { test2.isNil }).if({ 
	"yes".postln
}, { 
	"no".postln
});

// multi-line, multi-test
(
(test1 > 4) and: { 
	test2.isNil or: {
		test3.notNil 
	}
}
).if({ 
	"yes".postln
}, { 
	"no".postln
});
```

### Instance methods in the local context - **UNDECIDED**
Within an instance method, use the keyword `this` to explicitly refer to instance variables.

```supercollider
MyClass {
    var instVar;

    instanceMethod { |arg|
        this.instVar = arg 
    }
}
```

### Coordinate and transform arguments - **UNDECIDED**
**Use `theta` and `phi` for _azimuth_ and _elevation_ angles, and `radius` for radial arguments.**

```supercollider
HoaEncodeDirection.ar(in, theta, phi, radius, order)
```

**For a transform with a single angular argument, use `angle`.**

```supercollider
HoaRotate.ar(in, angle, order)
```

**For a transform with multiple angular arguments, use names indicating roles.**

```supercollider
HoaYPR.ar(in, yaw, pitch, roll, order)
HoaNFCtrl.ar(in, encRadius, decRadius, order)
```
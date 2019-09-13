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


## Overview
Generally speaking:
- The [SuperCollider Style Guidelines](https://github.com/supercollider/supercollider/wiki/Code-style-guidelines) are followed.
- "Receiver Notation" is preferred over "Functional Notation"
- [UNDECIDED] Explicit expression is preferred over terse and "Syntax Shortcut" reliant code.
- 


## Style Hierarchy
Styles can be broken down into two differentiating characteristics:
#### 1) Notation
- *Receiver Notation* (Generally preferred)
```supercollider
3.series(4, 10)
```
- *Functional Notation*
```supercollider
series(3, 4, 10)
```
#### 2) Verbosity
- *Sparse* ("modern", generally preferred)
```supercollider
k.isNumber.if {			// no parenthesis, space follows 'if'
	"This is true!".postln 
} {				// no comma, space separates cases
	"This is false!".postln
};
```
- *Verbose*
```supercollider
k.isNumber.if({			// includes parenthesis, compact (no space after 'if')
	"This is true!".postln
}, {				// comma-separated cases
	"This is false!".postln
});
```

### Hierarchy
The ATK generally prefers this hierarchy of the above distinctions
1. _Receiver - sparse_
2. _Functional - sparse_ - where receiver syntax is not available or the code will read clearer
3. _Functional - verbose_ - in cases where sparse syntax is not possible
  - e.g., `defer` statement with `*delta*` arg specified, and `fork` statement with `*clock*` arg specified.
    - These two cases happen with functional syntax, anyway, so that shouldn't be a problem
#### Oddity: `Function` method calls
For method calls on `Function`, especially those functions containing a multi-line code block, _Functional_ notation is preferred — _sparse_ with no additional arguments, _verbose_ when arguments follow the function. E.g. `fork`, `defer`, `block`, etc.
```supercollider
// Functional - sparse
fork {
	a = 45 / 23;
	"okok".postln;
	a * 2
};

// Functional - verbose (additional trailing arguments)
fork (
	{
		a = 45 / 23;
		"okok".postln;
		a * 2
	}, 
	AppClock
);
```
Just remember: _"Functional on a function!"™_

*An exception*—one-liners:
```supercollider
{ "post in two...".postln }.defer(2);   // receiver style ok for one-liners (optional)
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
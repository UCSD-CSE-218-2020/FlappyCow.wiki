# Postmortem Report #0

> **TA Note**: this example report serves to show you how to format content for your reports.
>
> It should _not_ however be taken as an example for the length or depth of disucssion in your reports. It is shorter and simpler than your actual reports should be.
>
> Some notes on tooling:
>   - You can write your report in any word processor or format you prefer.
>     - We recommend writing in an environment that supports collaboration such as Google Docs or Office 365.
>     - **Turn-ins must be Google Doc, Word Doc, or PDF.**
>   - For making UML diagrams, we recommend LucidChart.
>     - When creating a new document, look for the "Blank UML" template.

**Team Name:** Gorillionaires

**Team Members:**

  - John Citizen (A1234567)
  - Jane Doe (A2345678)
  - Harry Q. Bovik (A3456789)

In this report, we discuss the dependency inversion principle in the context of our project, `JungleSimulator3000`.

## Problem & Analysis

In `JungleSimulator3000`, we have the following classes (some code has been elided for brevity):

```java
class Banana {
    Gorilla getOwner() { /* ... */ }
}

class Gorilla {
    Jungle getEnvironment() { /* ... */ }
}

class Jungle { /* ... */ }
```

The dependency inversion principles states that "high-level modules should not depend on low-level modules". We note that this is not the case in our code, as any module that imports `Banana` will now transitively/implicitly depend on `Gorilla` and `Jungle`! We just wanted a banana, but we got the gorilla holding it, and the whole jungle too.

The following class dependency diagram illustrates the problem:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/uml-before.png)

## Plan



## Results & Reflection

We made the following changes to our code:

```diff
class Banana {
-    Gorilla getOwner() { /* ... */ }
+    IBananaOwner getOwner() { /* ... */ }
}

+ interface IBananaOwner { /* ... */ }

- class Gorilla {
+ class Gorilla implements IBananaOwner {
-    Jungle getEnvironment() { /* ... */ }
+    IEnvironment getEnvironment() { /* ... */ }
}

+ interface IEnvironment { }

- class Jungle { /* ... */ }
+ class Jungle implements IEnvironment { }
``` 

Our UML diagram now looks like this:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/uml-after.png)

> **TA Note**: Diffs are often much more legible when shown side-by-side. This also works better for slides. One easy way to generate these is to view the diff on GitHub and take a screenshot. For example (this example is taken from a different codebase than the rest of this example):

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/diffexample.png)

## Validation & Testing

> This section is not demonstrated in this example.
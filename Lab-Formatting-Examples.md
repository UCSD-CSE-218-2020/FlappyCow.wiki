# Postmortem Report #0

> **TA Note**: this example report serves to show you _how to format content_ for your reports.
>
> It should _not_ be taken as an example for the content, length or depth of discussion in your reports. It is a good bit shorter and simpler than your actual reports should be.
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

**Pull Request Link: ...**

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

> **TA Note:** You should cite (i.e.) link to relevant blocks of code in your repository. See [here](https://help.github.com/en/github/managing-your-work-on-github/creating-a-permanent-link-to-a-code-snippet) for instructions. For example: [(source)](https://github.com/wggster/Starbuzz/blob/ee200f88b5b6cd345e876c264a6d055007ecf35e/app/src/main/java/edu/ucsd/wgg/starbuzz/Drink.java#L10-L14).

The dependency inversion principles states that "high-level modules should not depend on low-level modules". We note that this is not the case in our code, as any module that imports `Banana` will now transitively/implicitly depend on `Gorilla` and `Jungle`! We just wanted a banana, but we got the gorilla holding it, and the whole jungle too.

The following class dependency diagram illustrates the problem:

<img src="https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/uml-before.png" width="200"/>

> **TA Note:** Generally, _dashed_ open arrows are used to indicate "dependency" in UML. The above arrows are technically "association" arrows (which are more general). Please use these undashed arrows, the professor prefers you only use dashed arrows when indicating "implements" (see example below). 

## Plan

Our plan to address this violation of the Dependency Inversion Principle is to refactor our code to ensure that all classes depend only on interfaces, and not on concrete classes. In particular, we plan to extract an interface from `Gorilla` that embodies "banana ownership", and an interface from `Jungle` that represents an environment in which a gorilla might live.

## Results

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

> **TA Note:** If you shorten/crop diff figures, you should cite the full diff by linking to the GitHub comparison page. For example: [(full diff)](https://github.com/wggster/Starbuzz/commit/cbd71ba6b7d96fcce44128f0e46b5909a8f9cb3f?diff=split)

Our UML diagram now looks like this:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/uml-after.png)

> **TA Note:** These dashed arrows, with a _closed_ arrowhead, are used to indicate "implements". 

> **TA Note:** Diffs are often much more legible when shown side-by-side. This also works better for slides. One easy way to generate these is to [view the diff on GitHub](https://github.com/wggster/Starbuzz/commit/cbd71ba6b7d96fcce44128f0e46b5909a8f9cb3f?diff=split) and take a screenshot. For example (this example is taken from a different codebase than the rest of this example):

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/diffexample.png)

## Reflection

Our plan was successful, as we now only depend on abstractions and not concretions. However, there are some problems with our new code. We anticipate that it is a large risk that in the future we will want to have more types of fruits and animals in our jungle simulation. Therefore, `IBananaOwner` is probably not very future-proof. 

## Validation & Testing

> **TA Note:** This section is not demonstrated in this example. Here you would explain briefly what new tests you wrote, why you wrote them, and how they relate to this lab. 
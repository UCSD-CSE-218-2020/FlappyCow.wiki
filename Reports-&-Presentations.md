# Reports & Presentations

This directory will be used for the lab report and presentation components of the course project.

Every week, you will be applying lessons on software design and architecture to the running codebase (FlappyCow) in this repository. With a couple exceptions, all labs involve refactoring and writing code.

In addition to your coding work, you are expected to complete a postmortem report each week, and to prepare slides to present to the class during group presentations.

Although this may seem like a lot, keep in mind that everything in your slides should be directly taken from your postmortem report, i.e. copy-and-paste and screenshots. 

## Postmortem Reports

> A postmortem report is a collaborative reflection that allows a team to assess the successes, challenges, and failures of a particular project after it is completed. In other words, it is an opportunity to conduct a retrospective analysis of work processes, team-collaboration, and technology use... 
>
> Importantly, postmortems are not used to lay blame on [anyone]. Rather, they are meant to identify and assess what went right, what went wrong, and what can be improved in future projects. (Source: Purdue Online Writing Lab)

You should work on this report together with your teammates. Doing so encourages reflection that will help your labs go even more smoothly in subsequent weeks. Try not to say "I'll write the code, you write the report". Not having written the code, the person writing the report will have little to say.

**Note:** A good way to approach this is to get your whole group together and designate a scribe. Hold a freeform discussion about how things went, with the scribe taking notes in a Google Doc (or comparable). This will provide a great outline for you to fill in with diagrams, code snippets, and further elaboration.

Your reports should contain the following sections. This will vary from lab to lab: for example, some labs do not involve actually working on code. In that case, you should focus more on the "Plan" section, but you won't have as long of a "Results & Reflection" section.

#### 1. Problem & Analysis

In this section you should state the problems you will be tackling in this lab, and identify how they manifest in your codebase. For example, if there were a lab only about the "Don't Repeat Yourself" (DRY) principle, you would in this section identify DRY violations.

You should make use of code snippets and UML diagrams (once they have been introduced) to explain and elaborate. 


#### 2. Plan 

In this section you should identify how you plan to address the problems you identified in the first section. In plain English, describe what you intend to do, with a level of detail appropriate to the focus of the lab. You can and should use diagrams or (pseudo-)code snippets here too as appropriate.

_You are very strongly encouraged to do this part _before_ you start writing code!_

#### 3. Results

In this section, you should include diagrams and snippets that illustrate the changes you made to FlappyCow, and contrast them with the diagrams from previous sections. For the actual refactoring, you should show before/after code, preferably on the same page.  If you are presenting, remember that space is limited on a slide, so you'll often need to show code fragments, not a whole class. There are many ways to show before/after code.  For example, you'll note that in github you can choose a side-by-side view (called [Split](https://github.com/wggster/Starbuzz/commit/cbd71ba6b7d96fcce44128f0e46b5909a8f9cb3f?diff=split)) or as a single view (called Unified).

Finally, if there is a subtlety in how the new code is an improvement, you should explain this as well.

#### 4. Reflection

In this section, you will discuss how well your plan went. What did you set out to do that worked well? What didn't work well? 

If your plan went great, explain why you think it worked well. But if your plan didn't go the way you hoped it would, that's okay! In fact, it's's expected. Identify what went wrong, and what you would do differently next time.

In most cases, it will be somewhere in between. Some things will work well, while others will prove to be more challenging than you expected. 

#### 5. Validation & Testing

For every lab that involves working on code, or refactoring your codebase, you should write a handful of appropriate tests. These might be unit tests, integration tests, UI tests, etc.  These tests are to demonstrate that your changes did not break the system.

In this section you should explain what tests you wrote and why. 

_For your in-class presentations, information from this section can be omitted._

### Important Things to Keep in Mind

- In your report, where appropriate, please "cite" (i.e. provide a link to) your code.  GitHub allows citing your code down to the line level. This helps the instructors peruse your repository more easily. Please either use footnotes, or a formatted links. 
    - https://help.github.com/en/github/managing-your-work-on-github/creating-a-permanent-link-to-a-code-snippet
- Your audience is the rest of the class. You can assume the reader will be familiar with FlappyCow, but don't assume they're familiar with _your version_ of FlappyCow.
- Your UML diagrams don't need to exhaustively include every single method or class. Include only what is needed to make your point! Less is often more!

## Slides

In addition to weekly lab reports, you should also prepare a slide deck to present to the rest of the class. The contents of these slides should for the most part be taken directly from your lab reports (screenshots and copy-and-paste).

Only a few teams will present each Thursday. You will be notified in advance if your group will be 

Your team's slides should cover the highlights of the main sections of your report as listed above, except for Verification & Testing, which you do not need to cover. Focus on identifying problems relevant to the lab and explaining what/how/why you did to address them.

[Here](https://d1b10bmlvqabco.cloudfront.net/attach/jfjxbkh74i03su/hf1mcpw4t7o322/jfn8uuk9gina/Lab_2example.pdf) is one example lab from a few years ago (and from a later Lab).  While no lab is perfect, it exhibits many of the qualities I'm expecting from your labs.  One shortcoming of this slide deck is that it doesn't always explain the problem so clearly.  They also don't show before/after code side-by-side.

Keep the following in mind when making your slides:

- You should plan on a 12 minute presentation. You might want to practice a little to get a sense of the timing. We can't let you run long because we want to give everyone an equal chance to present. Your whole team should participate in the presentation, taking turns.
- Use all the space on the slide.  Do not feel bound to having a big title area, big margins, etc.  Put the title where it fits best, or leave it out if it's not needed.  Bleed your content to the edge so that you can include as much content as you need and keep the text and images large enough. 
  - Keep in mind that very small text may not be legible to Zoom participants with limited internet connections, or who are sharing them with others.
- Try to fit before/after diagram comparisons and code diffs _on the same slide_. If this proves challenging, you should try to simplify your diagrams and snippets.
- Your report and slides should track very closely, just at different levels of detail. Someone who thought your presentation suggested a really interesting approach or refactoring should be able to go to your report to learn more.
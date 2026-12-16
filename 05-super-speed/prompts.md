# 05 · Super Speed: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you read the code behind it. Now the Director of
Product has asked you for a solution.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, what you found: what your brief
fixes and what it leaves out. Your brief and your prototype are in this
folder as `brief.md` and `prototype.html`. It then saves your work to
GitHub.

---

### 1.

interview me before writing the brief and instead of what Helen is asking for, focus on my point of view from the hypotheses markdown we created.

### 2.

let's start building a working prototype from the decision brief. interview me until you are confident in what i want you to build.

### 3.

I'd like to see the hero's phone screen and the responder console side by side. I'd also like an overview of the context of the changes we want to make in the next release all in one layout.

### 4.

Play the role of the top 10 heroes and handlers that are using the solution and provide feedback on the prototype. As They're providing feedback, I want each hero and handler to have or execute their review using different models (opus, sonnet, haiku) until they are aligned and then come back to me with a prioritized list of improvements we should make to the prototype before we actually share with our team and customers. Let me know if you have any questions before proceeding.

---

## What I found

**Lab A, the brief:** My brief fixes the 60-second wait that makes pings time out and the never-fading score that keeps four responders quiet (hypotheses 1 and 2 together) for the responders who went quiet, with Helen, Marcus and Wen Li as the people who decide and act, and it leaves out the closeness weight and the seasonal dip, and only touches briefly on out-of-area pings (still a lead), roadmap trade-offs (Helen's call) and handler console controls (a bigger build, not now).

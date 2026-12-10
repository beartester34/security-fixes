# Who checks the AI that marks the AI?

**Project:** [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) (`UKGovernmentBEIS/inspect_ai`), the UK AI Security Institute's LLM evaluation framework
**Issue:** [#6819](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6819)
**Fixed in:** `main` via [#6834](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6834) (merged)
**Type:** scoring correctness, not a security bug

Imagine a teacher marking exams who reaches an answer she can't read. Instead of marking it wrong, or asking the student, she gives it full marks.

That's roughly the bug I found in one of the tools used to test AI models. To see why it matters, it helps to know how AI testing got here.

## How AI testing started

For most of computing history, nobody needed to ask whether a computer's answer was *good*. A calculator is right or wrong. Software works or it crashes.

Then AI started writing essays, code, medical explanations and legal summaries. The question changed from "did it work?" to "is this answer actually any good?", and there was no clean way to tell.

So people built exams for AI: thousands of questions with known answers. Run the model, count what it gets right, and you get a score. That score decides which model is called the best, which one gets released, and which one companies pay for.

## The marker is an AI too

AI answers aren't multiple choice. They're paragraphs, and someone has to read each one and decide whether it's right. With thousands of answers per test and new models every week, people can't keep up.

So another AI does the marking. One model takes the test, and a second model reads each answer and returns a grade, usually `C` for correct or `I` for incorrect.

It works surprisingly well, and it's now how a lot of AI gets tested, including by governments. But it raises a question few people ask: who checks the marker?

## What I found

I went looking at that question in Inspect, the open-source evaluation framework from the UK AI Security Institute, the government body that tests AI models for safety.

> When an evaluation gave the grader its own custom instructions, and the grader replied `GRADE: Cannot determine`, Inspect's `model_graded_qa` scorer read that as `C`: correct.

So every time the grader was unsure, the model being tested got a point. A model that confused its grader scored *higher*, and looked better on paper than it really was.

There was no crash and no warning, just a quietly wrong number in a results table that someone might use to decide whether a model is good enough.

## The fix

I opened an issue asking how the scorer was meant to behave, and waited for the maintainers. Once they marked it accepted, I sent a fix so that a grade the grader can't decide on is no longer counted as correct. The maintainers reviewed it and merged it.

It's a small change in the code, but it means the score now says what it should.

## What to take from it

Next time you see "Model X scored 92%", remember there's often a second AI behind that number. Ask who marked the test, and what happens when the marker isn't sure.

If you run evaluations yourself, check what your scorer does with a grade it can't parse. Does it fail, skip it, or quietly count it as a pass?

## Timeline

| Date | What happened |
|---|---|
| 29 Nov 2026 | Opened issue #6819 |
| 30 Nov 2026 | Maintainers marked it accepted; fix PR #6834 opened |
| 1 Dec 2026 | #6834 merged |

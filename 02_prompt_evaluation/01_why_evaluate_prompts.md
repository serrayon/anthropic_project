# Why evaluate prompts

This lesson is concepts only, so there is no code to run.

Course video: https://www.youtube.com/watch?v=NJX7PRhV4kc

**The key idea:** writing a prompt is only the start. You also need a way to measure how well it works.

## Two different skills

| | Prompt engineering | Prompt evaluation |
| --- | --- | --- |
| Question it answers | How do I write a better prompt? | How well does this prompt work? |
| What you do | Use techniques such as multishot prompting (giving examples) and structuring with XML tags | Run automated tests on the prompt |
| Examples | Show Claude two sample answers before asking for a third | Test against expected answers, compare two versions of a prompt, review outputs for errors |

They work together: engineering gives you a change to try, and evaluation tells you whether it helped.

## Three things you can do after writing a prompt

1. **Test it once and call it good.** Risky: it can break as soon as a user types something you did not expect.
2. **Test it a few times and fix a corner case or two.** Better, but users will still send things you never thought of.
3. **Run it through an evaluation pipeline.** Score the prompt on many test cases, change it, and score it again. This takes more work and costs more, because each test calls the API, but you can trust the result far more.

Options 1 and 2 are traps that all engineers fall into, because it is easy to underestimate how varied real users' input will be. The course recommends option 3.

## What evaluation gives you

- You find weak spots before your users do.
- You compare prompt versions by score instead of by feel.
- You can tell whether each change made the prompt better or worse.

## How this connects to section 1

Take the math tutor prompt from [03_system_prompts.ipynb](../01_api_basics/03_system_prompts.ipynb). Trying it on one equation is option 1. Evaluating it would mean asking many different student questions and scoring each reply, for example on whether it gave a hint without giving away the answer.

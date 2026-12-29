# The project: teach Claude to set reminders

This lesson introduces the project for this section. There is no code to run yet.

Course video: https://www.youtube.com/watch?v=YukUpBmQ04s

**The goal:** tell Claude "Set a reminder for my doctor's appointment. It's a week from Thursday" and have it set the reminder and answer "OK, I will remind you."

## Three gaps, three tools

It sounds simple, but Claude is missing three things. Each one gets its own tool:

| What is missing | Tool | Function in the course code |
| --- | --- | --- |
| Claude doesn't know exactly what time it is | Get the current date and time | `get_current_datetime` |
| Claude can make mistakes when adding time to a date, especially many days ahead | Add a duration to a date | `add_duration_to_datetime` |
| Claude has no way to set a reminder | Set a reminder | `set_reminder` |

**A note on the first row:** the lesson says Claude knows the current date and is only missing the exact time. That is true in the Claude app, which gives Claude background information at the start of each chat. [That does not apply to the API](https://platform.claude.com/docs/en/release-notes/system-prompts/overview), which this course uses. There, Claude only knows the date if your request includes it, so this tool matters even more than the lesson suggests.

## How the tools work together

Say today is Monday, January 4, 2027, and you ask for a reminder "a week from Thursday":

1. Claude calls `get_current_datetime` and learns that it is Monday, January 4.
2. This Thursday is three days away, and a week after that is seven more. Claude calls `add_duration_to_datetime` to add 10 days and gets Thursday, January 14.
3. Claude calls `set_reminder` with "Doctor's appointment" and that date.
4. Claude answers "OK, I will remind you."

You don't write those steps in your code. Claude works out which tool it needs next from the result of the last one. That is what makes this project a small agent.

## The principle

When Claude can't do something reliably, give it a tool instead of trying to fix it with more instructions in the prompt. Telling Claude to "be careful with dates" doesn't make its date math reliable, but a few lines of Python do.

The next lessons build the tools one at a time, starting with the simplest: getting the current date and time.

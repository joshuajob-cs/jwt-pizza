# Curiosity report

> How can I apply the same principles I am learning about in DevOps to reduce toil for the Humor U
> stand-up comedy club, and help us to move forward as a club?

## The topic and why I find it interesting

I am an officer in the Humor U stand-up comedy club, and I am super curious about how I can apply what I am learning in my computer science classes and projects in order to contribute to the club. Before my mission there were like 30 people; when I came back we had like 4 people, which forced us to spend a lot of time on logistics and toil, rather than spending time on building connections with people and being creative in our comedy and in the way we ran the club. I was interested in how I could code quickly with AI and how I could use AI to write tests and verify the code, because AI provides an entirely new level of reducing toil. Tools that in the past would have been far too complex to be worth it can now be created much more simply. At the beginning of the semester I was more interested in the stand-up comedy club than in your class, but by the end of the semester I was using DevOps to do stand-up comedy.

I started by creating HTML pages that automated some of the busy work of the club (such as sending emails and filling out forms), and then I experimented with how I could verify the integrity of the forms. The entire purpose of the forms was to make a busy work task as intuitive as possible, so the UX needed to be really great. I found that AI was good at creating tests once I told it what I wanted, especially regression tests, so that the pages would not lose their functionality. However, even an advanced AI agent (Claude Opus) seemed to have little understanding of what might confuse the user, so I needed to go in many times and point out which parts of the webpage would be confusing for the user and design tests that would prevent this in the future.

These tests included checking the number of words and flagging areas with too many words. I also had a lint check the different design elements to make sure everything was consistent. Consistency was especially hard because I had to post the HTML pages on BYU's Brightspot, and the HTML pages were not allowed to share code like a normal web application would be able to. I wrote tests to check for things like having text to the right of a button instead of under it because I saw that it looked weird visually. These tests help me to have confidence that I can expand the webpages and add more without falling into the same traps that I did before. These tests are especially important when using AI to code the webpages because AI cannot perform well without some measure of what is working well and what is not. 

After I worked on the webpages, I had the *confidence* to take on something more complicated. I wanted to write code to automate video editing of the stand-up comedy routines for the club, so that we could spend our time writing and practicing the routines instead of cutting them up for YouTube. I needed to do some research to understand how I could write code to validate the manipulation of visual and auditory data. This was difficult to do because sometimes the code would identify a difference when I could not tell the difference, or sometimes I felt like something was wrong with the video and audio and I didn't understand what was wrong with it, or how I could write code to recognize it.

## How I researched it

## Current state of the art

## Experiments

### Reproduction

## What I learned

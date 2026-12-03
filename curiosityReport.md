# Curiosity report

> How can I apply the same principles I am learning about in DevOps to reduce toil for the Humor U
> stand-up comedy club, and help us to move forward as a club?

## The topic and why I find it interesting

I am an officer in the Humor U stand-up comedy club, and I am super curious about how I can apply what I am learning in my computer science classes and projects in order to contribute to the club. Before my mission there were like 30 people; when I came back we had like 4 people, which forced us to spend a lot of time on logistics and toil, rather than spending time on building connections with people and being creative in our comedy and in the way we ran the club. I was interested in how I could code quickly with AI and how I could use AI to write tests and verify the code, because AI provides an entirely new level of reducing toil. Tools that in the past would have been far too complex to be worth it can now be created much more simply. At the beginning of the semester I was more interested in the stand-up comedy club than in your class, but by the end of the semester I was using DevOps to do stand-up comedy.

I started by creating HTML pages that automated some of the busy work of the club (such as sending emails and filling out forms), and then I experimented with how I could verify the integrity of the forms. The entire purpose of the forms was to make a busy work task as intuitive as possible, so the UX needed to be really great. I found that AI was good at creating tests once I told it what I wanted, especially regression tests, so that the pages would not lose their functionality. However, even an advanced AI agent (Claude Opus) seemed to have little understanding of what might confuse the user, so I needed to go in many times and point out which parts of the webpage would be confusing for the user and design tests that would prevent this in the future.

These tests included checking the number of words and flagging areas with too many words. I also had a lint check the different design elements to make sure everything was consistent. Consistency was especially hard because I had to post the HTML pages on BYU's Brightspot, and the HTML pages were not allowed to share code like a normal web application would be able to. I wrote tests to check for things like having text to the right of a button instead of under it because I saw that it looked weird visually. These tests help me to have confidence that I can expand the webpages and add more without falling into the same traps that I did before. These tests are especially important when using AI to code the webpages because AI cannot perform well without some measure of what is working well and what is not. 

After I worked on the webpages, I had the *confidence* to take on something more complicated. I wanted to write code to automate video editing of the stand-up comedy routines for the club, so that we could spend our time writing and practicing the routines instead of cutting them up for YouTube. I needed to do some research to understand how I could write code to validate the manipulation of visual and auditory data. This was difficult to do because sometimes the code would identify a difference when I could not tell the difference, or sometimes I felt like something was wrong with the video and audio and I didn't understand what was wrong with it, or how I could write code to recognize it.

## How I researched it

I told AI about the problems I was coming up with in trying to automate stuff for Humor U. I was curious about the research that had been done on these problems. AI suggested some useful papers I could read. I started by researching the oracle problem, using Barr et al.'s survey [[1]](#references). The oracle problem is this: when a tester is designing a test they must create an input for the test, and then they must expect a certain output. It is easy to automatically generate inputs, but it is more difficult to generate correct outputs for these inputs. The thing that decides whether an output is right is called the test oracle [[1]](#references). Humans can often look at a test and identify whether the output correctly follows the input and therefore identify the output as either accurate or invalid. Can you really automate that? Take for example a test that asserts a function add(2,2) outputs 5. Before AI, only a human would be able to look at this test and say that the output clearly does not match the input. AI has at least partially solved the oracle problem. But it only knows this is wrong because humans of the past have performed the role of oracle for this problem already. Simultaneously it feels as though the oracle problem is more of a bottleneck than ever. AI can generate code quickly, and yet can never fully solve the oracle problem.

The oracle problem was present while I was writing HTML pages. AI could generate tests for these HTML pages and validate for example that the elements were all showing up on the page, and that clicking a button actually went to the correct location. In this case I think AI was a good oracle. It was intuitive to AI that the code should be reachable and should impact the user. But I was needed as an oracle to determine whether the webpage was showing the user what to do rather than telling the user what to do. I was able to notice that the page was a mess when the AI had no understanding of this.

Working with video and audio I wondered if I could even be a good oracle. Do I know what sounds and looks good? What viewers will like? While I was writing tests for the video and audio, there was no preexisting "correct answer". We have some reels from the past that have been successful, but was it because of the editing? Because the jokes were funny? Because we had a good crowd? Because the people who viewed it were good friends with the comic? Because the club was more popular back then?

I had AI summarize a few of the other sources for me:
- Metamorphic Testing [[2]](#references). I read some of it and asked AI questions to clarify what I did not understand about metamorphic testing until I understood it enough to call it out when it gave me examples that were not really metamorphic testing (e.g. testing audio sync with the wrong video is not metamorphic testing because you already know it is supposed to fail).
- Mutation testing [[3]](#references). I asked AI about what mutation testing is and defect injection.
- DNSMOS P.835 [[4]](#references). AI cited this as an example of how the industry attacks the problems I was experiencing with validating video/audio content.
- QC catalogue [[5]](#references). AI listed off the checks for me that were applicable for my project.

## Current state of the art

For Metamorphic Testing you test two or more inputs, and you examine the outputs. You make sure all outputs make sense in relation to each other based on a predefined rule [[2]](#references). For example I wrote code to sync the audio to video. If the code works correctly, then the audio should sync correctly regardless of where the video starts. So I could cut the video at different points e.g. 10 seconds in and 20 seconds in, and verify that the sync also starts the audio ten seconds later and 20 seconds later respectively. Since we had two cameras recording the same thing at the same time we could also verify that the sync syncs audio to the same point in time on both cameras. Metamorphic testing works even when you don't know what the correctly edited time is because it compares two runs instead of checking it against a correct one. It cannot prove what is correct, but it can find bugs.

Defect injection is when you purposely change an input to a bad input and see if the tests catch it. For example I can alter the audio or video and see if my program flags it as bad quality. Mutation testing is when you alter the code to make sure it fails the tests [[3]](#references).

No-reference quality testing can use machine learning to alleviate the oracle problem. Audio and video companies label content with human ratings and the model predicts what rating a human would give something [[4]](#references).

The EBU is the European Broadcasting Union. They provide a list of things that are useful to verify on video/audio before posting it [[5]](#references). This was useful because I didn't even know what checks I wanted my program to run on the video/audio. I didn't know what to look for. 62 of their 356 items were human-only review, such as checking that the audio can be understood and isn't distorted. These checks are still problematic because I don't know if I would notice audio being distorted, but I can expect at least that comics will review their own sets after I post them to YouTube and tell me if something is wrong.

## Experiments

### Reproduction

## What I learned

Something I might want to explore in the future is unsupervised machine learning as an automated oracle. Because by definition it is supposed to find patterns without labels from a human. But are these patterns even useful if humans don't assign meaning to them afterwards? How much of the oracle problem does unsupervised learning solve? Would it be considered a solution to the oracle problem if a program could analyze user statistics and rewrite itself to solve the problem (as PostHog tries to enable to some extent), or does this place the users as oracles (and turn them away because they want the code to be functioning perfectly before they see it)?

## References

1. E. T. Barr, M. Harman, P. McMinn, M. Shahbaz, and S. Yoo, "The Oracle Problem in Software Testing: A Survey," *IEEE Transactions on Software Engineering*, vol. 41, no. 5, pp. 507–525, May 2015. doi: [10.1109/TSE.2014.2372785](https://doi.org/10.1109/TSE.2014.2372785)
2. T. Y. Chen, F.-C. Kuo, H. Liu, P.-L. Poon, D. Towey, T. H. Tse, and Z. Q. Zhou, "Metamorphic Testing: A Review of Challenges and Opportunities," *ACM Computing Surveys*, vol. 51, no. 1, Article 4, Jan. 2018. doi: [10.1145/3143561](https://doi.org/10.1145/3143561)
3. Y. Jia and M. Harman, "An Analysis and Survey of the Development of Mutation Testing," *IEEE Transactions on Software Engineering*, vol. 37, no. 5, pp. 649–678, 2011. doi: [10.1109/TSE.2010.62](https://doi.org/10.1109/TSE.2010.62)
4. C. K. A. Reddy, V. Gopal, and R. Cutler, "DNSMOS P.835: A Non-Intrusive Perceptual Objective Speech Quality Metric to Evaluate Noise Suppressors," *ICASSP 2022*. [arXiv:2110.01763](https://arxiv.org/abs/2110.01763)
5. European Broadcasting Union, "EBU QC" (Tech 3363), file-based quality control item catalogue. [qc.ebu.io](https://qc.ebu.io) · [tech.ebu.ch/groups/qc](https://tech.ebu.ch/groups/qc)

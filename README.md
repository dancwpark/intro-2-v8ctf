# Introduction to V8CTF
Documenting my start with v8ctf.

Getting started before seemed confusing with documentation that looked out of date (I have never actually looked through them to see if they were in fact out of date). And because I was looking out of curiosity and not to actually participate, my search generally ended there. 

## Start
I always started by googling some variant of `v8CTF` and get brought to this page: https://google.github.io/security-research/v8ctf/

But running the command `nc chrome-137.v8ctf.ctfcompetition.com 1337` returns `nc: getaddrinfo for host "chrome-137.v8ctf.ctfcompetition.com" port 1337: Name or service not known`. 
The v8ctf page is sparse so it glosses over some details that may be useful for the newcomer.
The version number (e.g., 137) is old; infrastructure for older versions get torn down as Chrome gets a new stable rollout.
At the time of writing this, 158 is currently deployed. 

I found a more useful page: `https://github.com/google/security-research/blob/master/v8ctf/rules.md`

This page still has some outdated information, such as the link to a Discord server.
After looking through the linked server, I noticed a message from 2024 saying a new Discord server was created for kernelCTF and v8CTF (xCTF). 

### Submissions
`https://docs.google.com/spreadsheets/d/e/2PACX-1vTWvO0tFNl8fJbOmTV1nwGJi4fAy5pDg-6DsHARRubj8I6c7_11RQ36Jv735zj9EQggz6AWjAOaebJh/pubhtml`

The above link shows public v8ctf submissions. 
Of note:
* Version: The milestone the submission targeted
* Status: [confirmed/invalid/blank] - I take it that this shows whether a reward was taken. 

## What's the game loop?
As somebody coming from the world of Jeopardy-style CTF, one of the first questions that came to mind was "What is the general loop?".
* What is a problem/challenge?
* How do I solve the problem/challenge?
* How do I submit a solution?
* What's next?

This is what I've gathered so far:
* The Discord server announces when a new version is out (e.g., M158).
* The challenge is running on the kCTF infrastructure
    * Kubernetes + njsjail
* The challenge is a version of V8; the goal is to exefiltrate the flag
* `https://github.com/google/security-research/blob/master/v8ctf/rules.md` contains submission details

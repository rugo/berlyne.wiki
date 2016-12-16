# Berlyne
Berlyne is a IT security training's platform using the concept of [CTFs](https://ctftime.org/ctf-wtf/).

On this page, some of the terminology used in the project will be explained.

## Problem
A problem is a vulnerable piece of software running in a virtual machine. A problem could also be called "task", "challenge" or "service". 

A problem is assigned to a [course](#course) or multiple [course](#course)s. By exploiting the vulnerable service, a [flag](#flag) is retrieved. By submitting a flag in the [course](#course), the problem is marked as solved and the [participant](#participant) gets the amount of points assigned to the problem.

A problem should always use the flag stored in the file **/opt/flag.txt**.

## Course
A course has a [teacher](#teacher), [participant](#participant)s and [problem](#problem)s assigned to it. It has a start time ([problem](#problem)s get visible) and a deadline (no [submission](#submission) possible, [problem](#problem)s are still visible).

## Submission
A submission is a flag and a [write up](write-up) linked to a [problem](#problem), submitted by a [participant](#participant).

## Flag
A flag is a text string stolen from a [problem](#problem). If a correct flag is put into a [submission](#submission), the [participant](#participant) gets points. 

Automatically created flags always match **flag{[a-zA-Z0-9]}**.

## Write Up
A short explanation of how a [problem](#problem) was solved.

## Participant
A person, registered to the platform, participating in a [course](#course).

## Teacher
A person with special rights, that created **or modified** a [course](#course) and can view the [course](#course) [write up](write-up)s.
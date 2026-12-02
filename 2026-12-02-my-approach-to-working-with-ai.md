# My approach to working with AI has changed again

![An engineer reviews an AI coding agent working on a software package through clear contracts, editable guidance, and separate Git commits with rollback support.](assets/2026-12-02-clear-contracts-reviewable-changes.png)

My approach to working with AI has changed again.

Before AI became part of my workflow, code quality already mattered because software was a team effort. Clear boundaries and readable code helped us understand each other’s intentions and work together with less friction.

When I first started using AI, I gave it relatively narrow tasks: implement a utility, discuss a technical approach, or explore an algorithm or architecture.

I still copied, adapted, or rewrote the code myself.

Recently, I built my first standalone Python API testing project from scratch with AI assistance. I started with a requirements document and an analysis diagram. After several rounds of discussion, I had a working version.

The code came together quickly. But parts of it were messy and difficult to read.

That experience made me reconsider how I delegate implementation.

I’m now moving toward a TDD-driven workflow: clarify the requirements, define concrete test cases, and establish the interface contract before handing over more of the implementation.

With that boundary in place, I can treat the implementation as a black box when using it. I can check whether it fulfills the agreed contract without needing to follow every internal detail.

The quality inside that box still matters.

But a stable interface and meaningful tests give me room to improve it incrementally. I can review and refactor the internals while checking that the expected behavior remains intact.

This connects with something I wrote several months ago: good design should solve the current problem with complexity the team can understand, while leaving room for the next step.

I’m beginning to see that “room for the next step” more concretely.

It means clear contracts, testable behavior, and boundaries that let the implementation evolve.

My role is changing as I delegate more code writing to AI. I’m spending more attention on defining those contracts, checking the evidence, and deciding where refinement is needed.

That is still engineering work—and it shapes how confidently I can delegate the rest.

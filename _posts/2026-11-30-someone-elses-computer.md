---
layout: post
title: "Someone Else's Computer"
---

<figure>
  <img src="/assets/images/path.webp" alt="Ink illustration of a black path winding across pale ground. A child in a butterfly-print kimono sits at the near end; a figure on crutches walks along it in the distance.">
  <figcaption>Illustration by Toshio Saeki (佐伯俊男).</figcaption>
</figure>

> The journey of a thousand miles begins beneath one's feet.
>
> — Lao Tzu, *Tao Te Ching*

I've been thinking a lot about *abstraction debt*. Every layer of the stack is a promise that you don't have to understand the layer underneath it. You click *Create*, and a virtual machine appears somewhere, attached to a disk that lives somewhere else, reachable over a network you never cabled. The promise is mostly kept, which is exactly the problem. You can get surprisingly far in the cloud without knowing what's actually happening. The debt only comes due when something breaks, and then it comes due all at once.

I am living proof. By any honest measure I'm a cloud noob. Not the humble-brag kind. I open the Azure portal, stare at forty services with names like *Microsoft.Network/networkSecurityGroups*, and quietly breathe through my mouth. I know the nouns. I couldn't tell you how they fit together.

There's an old line that *there is no cloud, it's just someone else's computer*. People usually say it dismissively. I've started taking it literally. If it really is someone else's computer, then the useful questions are the boring ones. Who is allowed to touch it? Where do its disks live, and how many copies are there? How is its network wired, and what happens when it goes down?

Those questions are more or less the syllabus of the [AZ-104](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/). So that's what I'm doing.

* * *

I have mixed feelings about certifications. A cert is a lossy compression of competence. The exam can check whether you recognize the right answer in a list of four. It can't check whether you can recover when the wrong answer is already running in production. Plenty of people hold the paper without the skill, and plenty of people have the skill and never bothered with the paper.

Still, the syllabus is a map. It tells you which territory exists, even if you haven't walked it yet. For someone starting from zero, that's most of the value. I don't need to know everything about identity, storage, compute, networking, and monitoring. I need to know that those are the five rooms in the house, and roughly what's in each one.

Networking is the room I'm most afraid of. Every distributed systems person eventually learns the [fallacies of distributed computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) the hard way: the network is reliable, latency is zero, bandwidth is infinite. I'd like to learn them the cheap way, in a lab, on a free tier, before anyone is paying for my mistakes.

* * *

So why write about it in public?

Partly because writing is the most honest test of understanding I know. If I can't explain why a rule isn't letting traffic through, I don't understand the rule. I've just memorized its shape. A blog post doesn't let you hide behind a multiple-choice answer.

And partly because the internet is a decent accountability device. It's a lot harder to quietly abandon something you announced.

That said, the portal is open in another tab. The path is long and I can't see where it bends. But it starts right here, under my feet.

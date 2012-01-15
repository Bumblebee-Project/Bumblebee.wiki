Even if this project has less than one year, it already has a long and confusing history. This page is here to help everyone having a better understanding of where we are now.

***

# The beginning

## Optimus appears

Optimus, and its prequels, started to appear in late 2008 for the latests, early 2010 for the big one.

When talking of Optimus, the first thing to do is to describe what this it. And the best for that is the nVidia description of their own technology :

> As the notebook industry continues to grow, consumers are trying to find the best compromise between battery life and performance. With the increasing popularity of HD media, gaming, and GPU powered applications, the number of GPUs included in notebooks continues to increase.
> While integrated graphics has historically delivered good battery life, it has failed to deliver the graphics and GPU performance end users demand. As a result, a few years ago NVIDIA developed a technology dubbed “switchable graphics” which allowed the end-user to choose which display adaptor would be used. In essence, this technology brought the best of both worlds, as it offered the battery life of an integrated graphics solution and the performance of a discrete GPU. Unfortunately, there were limitations to the technology resulting in the end user having to execute a fairly involved procedure to harness the most from the platform, resulting in only 1% of users ever switching between the two graphics systems.
> With NVIDIA‟s new Optimus technology, users can now experience the full performance benefits of a discrete GPU with the battery life of an integrated graphics solution. NVIDIA Optimus automatically, instantaneously, and seamlessly optimizes the notebook to offer the best performance or best battery life depending on the application. And it simply works.

... under Windows.

## The first attempt for Optimus under Linux : Prime

Indeed, while many recent notebooks with a discrete nVidia card in it and an i3/i5/i7 processor use the nVidia Optimus technology to improve battery life, this software solution is unfortunately only available in Windows 7 and later.

So what was going on under Linux during this time ?

In the beginning, there was nothing. And some machines, you wasn't even able to boot because of kernel panics caused by nouveau, and on all, if you install the nvidia proprietary driver (which is recommended on Ubuntu by the system), it replaces intel in Xorg, preventing it to launch, so that people we're facing a black screen at boot end.

So, nVidia Optimus users cried for a solution. David Airlie, nouveau and kernel developer, wrote [an article on his blog][1], showing his first proof of concept of hybrid graphics working on Linux. He called his project Prime, and thus birth the long term project for supporting hybrid graphics under Linux. But it wouldn't have been ready for users before a while (and now, in 2012, it is estimated to be available in 2013).

So, users didn't stop to cry for a solution.

## An end-users solution arrived to the Linux world

Then came Martin Juhl with a workaround which he named Prime-NG. Since it was not even remotely close to a real solution like Prime, he renamed it to bumblebee. The names Optimus, Prime, Bumblebee and Ironhide all come from the Transformer
movie if anybody wonders.

The workaround (he called it a "solution", but we prefer to speak of a "workaround") was announced on the [hybrid graphics mailing list][2] and varying success had been reported.

## The schism

The project pursued its developement, and there were more and more users, and going with them, more and more contributors. The project caught many attention after [the famous rm -rf /usr bug which has been spread on Reddit][3].

Some new features appeared, an online database has been added to bumblebee, containing user-submitted configurations and later ACPI calls had been introduced. Occasionally, users contributed to the code, and at some point, ArchangeGabriel and Lekensteyn have become more active than MrMEEE on the project. Samsagax has also always been there, and he position was the quite the same.

The two weeks absence of MrMEEE in lat July 2011 achieved to decide them that an organized team was mandatory, because the project can't go further under its current shape, where one man was managing the whole thing, with oll others needing his approval before doing something. Indeed, after all problems encountered because of one-branch policy (changes were merged directly in the main branch, and the PPA was updated right after), the fact that they can't be fixed rapidly because MrMEEE was the only one to be able to push changes, ... So, as we were not any longer agreeing on the future of the project with MrMEEE, we decided to fork it and restart on our own. By the way, we've ever stayed in good terms with him, and are still (by the way, we would like to thank him for the effort he makes in helping us clarify the situation for everyone with our 3.0 release).

# A new start

## The rebirth

We decided to rewrite the old MrMEEE/bumblebee codebase which contained some design flaws. We instaured a new development architecture, a managed organization, and started to rewrite everything from scratch. During this process, we got rid of the online database. This allowed for offline and more secure installation. MrMEEE decided not to take part in this project and instead removed support for distributions other than Ubuntu and continued with the name Ironhide. We continued with the name "Bumblebee", and use TBP/Bumblebee (TBP = The Bumblebee Project) to distinguish from the original MrMEEE/bumblebee.

Unfortunately, this caused a lot people to believe that Bumblebee was dead and that Ironhide is better or even "deprecates" TBP/Bumblebee. Although the configuration database is quite horrible (it downloads unconfirmed scripts which can contain even malicous or incomplete code), it sometimes just "works". The Bumblebee Project team decided not to supply with such a feature by default because we're focused on stability. A lot issues on https://github.com/MrMEEE/ironhide/issues are a result of misconfigured ACPI calls.

## A floating support of power management

This has been taken mitigately by the users, they were recognizing that stability is something important, but most of them were impatient of the calls return. So that we opened a page on our wiki, explaining why we did remove them.

Power management was temporary removed because Bumblebee was using wrong ACPI calls in order to turn the card off and on. This had some side-effects:

- "FATAL: Error inserting nvidia_current (.../nvidia-current.ko): No such device" errors on loading the nvidia module
- Hang during booting, shutdown or suspend
- BIOS settings which appears to be modified
- Other operating systems not recognizing the graphics card anymore

Below is a story which may make you understand better why our ACPI calls were wrong. It has been copied from a conversation on #bumblebee on Freenode.

**Lekensteyn**

> Okay, let's assume a building with dirty windows. You'd like to see more sun
> and therefore asks a worker to hire someone to get that job done. The worker
> has never learnt how to clean a dirty window properly, but guess that a rock
> might be the right way to do it. He asks a kid to try cleaning the window
> with a rock. Now, different things may happen:
>
> * the window gets scratched and it even gets more darky
> * the window breaks and nothing blocks the sun anymore
>
> In the first case, it has gotten worse. That's the "Module not found" horror
> and suspend/ lock up issues. In the second case, you won't guess that something
> is wrong because you achieved your goal: the sunshine is better. Anyway, the
> right solution is obviously cleaning the window with a cloth but not before the
> window is repaired, which is our current task.

The ACPI call methods are rocks. The kid is just a messenger, the `acpi_call` module. That worker is the Bumblebee developer team.

## Return of the Power Management

Starting with 2.4, we added back support for Power Management. We didn't had finished to read the 700 pages of the ACPI specifications, so that it was still a potential risk, and we warned that we won't give any support if users experienced problem with it at this time. All above problems were still suceptible to occur, although we had made things more secure, so that unless people were using very bad calls, it would have been quite OK. And indeed, it had been, but they were still some issues we want to get rid of.

After some more researches on ACPI, and thanks to the users submitting their ACPI tables, we gathered enough knowledge and informations, so that Lekensteyn was able to create a new module superseding acpi_call, that he called bbswitch.

## And born again

At the same time, Thulinma started to rewrite the project again, transcoding everything to C. A new person in the team also give the project a great boost, which yielded in a whole new Bumblebee. After two months of development, the new Bumblebee 3.0 "Tumbleweed", got out of the repo, providing to everyone the best support that has ever existed for Optimus under Linux. Great performances, automatic power management, a lot of new features, that's what resulted from our team work until now.

## An end to the story ?

We've not been sitting down as you can see, and we're not going to do so now, because we still have a lot of things we want to put in Bumblebee: HDMI output support, VDPAU and alternatives backend, an UI for the users, ...

But this story will have an end, because one day, Prime will land in Linux, and also Wayland should, and this will make Bumblebee obsolete. But they will ever be things from this project in our memories, and also in our system, as some of our work has been included in the Linux kernel.

## Afterword

While Ironhide is the work from one man (Martin) and receives no code review from other developers, the Bumblebee Project team has several developers with varying distributions. The main contributors (in random order) are:

- Samsagax (Arch Linux + nouveau)
- ArchangeGabriel (Ubuntu + nvidia)
- Thulinma (new since Bumblebee 3 (unreleased yet), Mandriva + nvidia)
- Lekensteyn (Ubuntu + nouveau / nvidia)

Hopefully you now get a better overview of TBP/Bumblebee and the difference
with Martins projects.

 [1]: http://airlied.livejournal.com/70348.html
 [2]: https://lists.launchpad.net/hybrid-graphics-linux/msg00936.html
 [3]: https://github.com/MrMEEE/bumblebee/commit/a047be85247755cdbe0acce6f1dafc8beb84f2ac

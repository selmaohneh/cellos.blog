---
title: "OSCP+: Try Harder at 2 a.m."
subtitle: "My journey from the course material to a 21-hour exam day"
teaser: >-
  Here comes the obligatory "I passed my OSCP+ exam" post: my preparation, the exam day, and what I'd tell anyone starting out.
date: 2026-12-15T07:00:00Z
slug: "oscp-try-harder-at-2-am"
tags: ["cyber security"]
---

![golden maneki-neko lucky cat on an open hand in front of a pink background](/img/oscp-try-harder-at-2-am/gold-maneki-neko.jpg)

*Photo by [Malvestida](https://unsplash.com/@malvestida) on [Unsplash](https://unsplash.com/photos/H9jiKHTpOrU)*

Here comes the obligatory "I passed my OSCP+ exam" post. Why? Because a year ago I was also really curious and had lots of questions and worries before things finally got going. Many posts like this one helped me, calmed me down or cleared up question marks. With this post I want to return the favor and give something back.

So here's a look at my OSCP journey!

## Background and motivation

Let's start with prior experience and motivation, because many people wonder what career level the course is actually meant for.

By now I have a decent number of years of experience as a software engineer, so the terminal, software and scripts were never really foreign to me. Hacking has also always fascinated me somehow, and to me it's cool in a Mr. Robot / Matrix kind of way (even though reality has little to do with that, of course).

My main motivation for getting deeper into cybersecurity, however, is the current AI craze. More and more non-developers are vibe-coding tools and solutions without ever looking under the hood themselves or ensuring quality in any other way. That may be fine for hobby tools, and everyone thinks your vibe-coded app is really cool, but with medical devices, for example, that suddenly stops being okay. Nobody wants to be hooked up to a ventilator whose software nobody has ever looked at, and nobody wants to sit in a plane whose software was written by AI. That queasy feeling is there after all.

And this slop is growing rapidly. At some point it's going to blow up, and October 2026, with Java2Shell, [PHP2Shell](/the-zero-day-dilemma/) and a new zero-day seemingly every other minute, confirmed that once again. My thinking was that understanding and living cybersecurity will become more and more important, so that maybe I can be of help when it's time to sweep up the slop pile.

That's why in 2025 I started with my first OffSec certification: **OSCC**, which you get by completing the **SEC-100** course, a "beginner" course that explains the fundamentals and gives a good overview. At that point I simply didn't dare to go straight for the big OSCP. In hindsight, SEC-100 was a bit disappointing for me, since it had a strong regulatory focus and, in my opinion, the technical, hacky stuff came up a bit short and was kept too shallow. But I had gotten a taste for it, so in January 2026 I decided to tack the OSCP on right away.

## Learning phase

I was in the lucky position that my employer covered the cost of the course and also let me spend part of my working hours going through the course material. For me that came to about **7 hours a week**.

During that time I simply read the course material from front to back, tried to understand it and solved the exercises for each chapter. That was a cool time: you get to know lots of new tools, can apply them hands-on right away, and feel very well prepared, partly because the entry is relatively gentle.

Alongside that, I kept my notes in my second brain and, following a lot of advice, tried to include every command and every use case there somehow. I've already written [a post about my study notes](/building-a-second-brain-in-obsidian/).

That went on, sometimes more and sometimes less, for **8 months**. Now and then there was vacation, now and then there were breaks due to a lack of motivation, but in general I was able to work through the content well.

Towards the end, though, it got a bit tough. The Active Directory chapters are really lengthy and sometimes hard to follow. By the 27th impacket-whatever command you eventually zone out and start reading without really taking anything away. So in September 2026, Active Directory was my Achilles' heel. But I couldn't stand the sight of the OffSec Learn portal anymore — I finally had to start practicing hands-on!

## Practice phase

The practice phase ran from September until my exam at the beginning of December, so roughly 3 months. All in all, my preparation took almost 11 months.

### Choosing boxes

Which boxes are good for practice? [TJ Null's list](https://docs.google.com/spreadsheets/u/1/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8/htmlview) gets mentioned again and again, and I stuck to it too, because of course I couldn't know any better.

The list is divided into a bunch of Linux boxes, many Windows boxes and a few AD boxes. I focused exclusively on OffSec's boxes in **Proving Grounds**.

### Linux first

I started with the Linux boxes, and that was a good decision, because Linux is Linux and things just go more smoothly. With Windows boxes you keep having to fight with the tooling.

So at first I solved about one Linux box per day — in the beginning, of course, only with lots of hints or by reading walkthroughs. But rest assured, that's not a problem at all!

> The only important thing is that you learn **why** you failed, because that's the information that has to go into your cheat sheet.

Those are the notes you'll take into the exam, your game plan. They're not your study notes, but (in my case) a dedicated vault containing only the things I need while hacking. Over the course of your practice journey, every command should end up there, ready to copy and paste (nmap scans, gobuster scans, nxc sprays, every single privesc workflow you've ever done).

Bit by bit my cheat sheet got better and better and laid out a clear path — a pentest with a methodology/process, basically. Essentially a checklist you can use to solve any box.

### Then Windows

After working through about **15 Linux boxes**, I switched to Windows boxes, and immediately felt stupid again. In the Linux world I had become routine by then, and file transfers, privesc and looting were second nature to me. On Windows you basically have to learn all of that again, since the tooling and the approach are fundamentally different. That was annoying. But here, too, things got much better after a few boxes as my cheat sheet grew.

From then on I alternated between Linux and Windows boxes until I had done about **30 boxes in total**.

### Active Directory

Then it was time to dig deeper into Active Directory boxes, and oh boy, that was demotivating. First, because I had skimmed the content, it wasn't my strong suit anyway, and second, the labs were completely different from the methodology of the countless boxes I had done so far.

When you've reached the point where you can confidently rely on your notes, it's quite a demotivating slap in the face to suddenly find none of your methodology applies. AS-REP roasting, Kerberoasting, nxc spraying, LDAP enumeration — so many new topics, and so late in the practice phase.

### An ode to AI

This is where I have to start my ode to AI, because having Claude as a sparring partner was super helpful here. Sometimes you need an "explain like I'm 5". Sometimes you need a "why doesn't this work?" or "what's the difference between these two commands?". AI is simply unbeatable at that, and I was able to catch up on the understanding I'd missed fairly quickly and add it to my notes.

While AI chat tools are banned during the exam, I'd definitely recommend that everyone use them for studying! What a time to be alive.

And yes, I know this sounds like a contradiction after my rant about vibe-coded slop. But there's a big difference: blindly shipping AI-generated code into safety-critical software is a problem, while using AI as a tutor to actually understand things yourself is incredibly powerful. For self-study, it's damn good.

That's also when I realized that "normal labs" and "AD sets" are completely different in terms of approach:

- **Standalone boxes:** mostly enumeration, finding an exploit, initial access and privesc
- **AD sets:** more like enumerate, spray, repeat

### Practice exams

In mid-November, about 3 weeks before the exam, I did the practice exams **OSCP A, B and C**. They confirmed what I already had a feeling about: the standalone hosts went really well and were usually rooted quickly. On the Active Directory sets I occasionally had to peek and also add to my notes.

So, as a little motivational boost: even if you're at the end of your learning process and doing the practice exams, it's okay to have to look up walkthroughs.

## Hardware setup

All year I worked on a Kali VM hosted on my private Proxmox server. That worked great and had been thoroughly tested by the time of the exam. Everything worked: resetting the VM, copy/paste between host and VM, and so on.

But the day before the exam I read through the exam FAQs once more, which I'd recommend to everyone, and saw that **everything has to happen on the host machine!** So my Kali VM on my remote server was not allowed.

So on the afternoon before the exam I still had to switch my setup: take a snapshot of my VM and set up VMware on my computer. Thankfully, that went without any problems and worked just as well. But you can spare yourself that by going with the right setup from the start.

## The exam

### Check-in

Then the day finally came. The family had been instructed not to come into the office. Drinks and snacks were ready. ID ready (digital, too).

As requested, I was online and in the proctoring tool 15 minutes before the exam (at 6:45 in the morning). But no proctor showed up. Still nothing 5 minutes before the start of the exam. I was just about to reach out via the help chat when one finally appeared. Phew...

The pre-exam stuff took a good 20 minutes: showing my ID, scanning the whole room with the webcam, answering a few questions and explicitly agreeing to a few rules in the chat. I had a laptop connected to an external monitor and wanted to simply keep the laptop closed. Unfortunately that wasn't allowed, so I had to open the laptop screen, explicitly set it to mirror, and show all of that to the proctor in the settings. Then I had to run a few scripts from the proctor and upload the output via upload.offsec.

The proctor acknowledged that he had been a bit late and pushed the start time back by 30 minutes. And then it began.

### The standalone hosts

The VPN connection pack for connecting to the exam environment arrived by email. The exam control panel showed the scopes of the individual hosts.

I had decided beforehand to start with the standalone hosts. Unfortunately, in my case that was a demotivating start: after about 2 hours of enumeration I hadn't found an entry point for initial access. So at that point I jumped to host 2. That one was rooted in no time (of course I'm not allowed to spoil any content here). And standalone host 3 was relatively easy too.

So after about 6 hours I had 2 of the 3 boxes done — standalone 1 still open, AD set still open. Time for a lunch break with a good feeling. I'd already announced that things were going well and that maybe I'd even be done by tonight and could binge a show on the couch. But I celebrated too early.

### The AD set

After lunch I moved on to the AD set. And oh boy, that was really hard — mainly because it wasn't like during the practice phase. My basic idea of the AD sets was enumerate, spray, repeat. In reality it was more like 3 connected standalone hosts: a lot more exploitation and post-exploitation looting than expected. And all of that, of course, with wild port forwards and listeners via ligolo-ng, you name it.

Long story short: I hacked, enumerated and tried things until 2 a.m. — that's 16 hours straight (not counting the many short breaks). Without success. At that point I wanted to give up, because I really didn't know what to do next and was tired as fuck. So off to bed.

But of course I couldn't fall asleep. As soon as I closed my eyes, commands were flickering in front of them. After 15 minutes it occurred to me that it would be pretty shitty to give up now when I still had almost 8 hours left...

> **Try harder!**

So back up and back to work with a fresh mind.

And then, after some more enumeration, it finally clicked. I was finally able to hop onto the domain controller, which made the whole domain fall, and all the flags could be collected. At 4:30 I went back to bed. After 21 hours I had finally taken over 2 standalone hosts and the entire domain. Enough to pass: each standalone host is worth 20 points (10 for initial access, 10 for privesc), and the AD set is worth 40 points (10 for each of the two clients, 20 for the domain controller). That made 2 × 20 + 40 = **80 out of 100 points**, with 70 needed to pass.

### The report

Then about 3 hours of sleep. The next morning it was all about writing the report.

For that I took out my notes again and clearly wrote down the exact attack chain for each target, because that's what has to go into the report. Everything else — my failed attempts, findings that weren't relevant to the attack chain, etc. — I explicitly left out.

Honestly, the report came together easily, because I had documented everything well: every command was in my notes, a lot was screenshotted, and of course I had the proofs. I used the official template as a guide, but wrote it myself in Markdown and converted it to PDF afterwards. Keep it simple.

Report uploaded, beer opened, done for the day. That was the Saturday. The result came on Monday evening: **passed!**

👉 [My OSCP+ certificate](https://credentials.offsec.com/98b01c4a-88fe-43fa-981a-79b2c68bdeaa#acc.5MNBTlHW)

## Thoughts on the OSCP

I remember that the OSCP used to be the holy grail of hacking for me — so far away and out of reach. After actually doing it, you'll notice that the OSCP is still a "beginner" certificate. Yes, it's the certificate HR looks for when hiring pentesters, but there's so much more to learn after it.

And when I skim through my exam report, I can honestly say that it was fair. There were many tricky problems in it, but also a few low-hanging fruits. The OSCP is not rocket science. I think any technically interested and passionate person can do it in a year. Just try harder, as OffSec would say.

I think the ban on AI chatbots is a little outdated by now. I get that OffSec wants to test the understanding of the professionals they certify, but banning such a tool can't be the solution going forward, since AI is here to stay. Instead, I'd suggest adjusting the exam accordingly: make it harder, but let candidates use AI chatbots to craft commands, brainstorm next steps or grasp what they're looking at.

Also, where is my goddamn coin? 😂 I would have loved to get some physical congratulations gift — some stickers or a challenge coin. But the digital cert is all you get. I knew that beforehand, though.

## Random tips

- **Use Penelope instead of plain nc as your listener.** It's so good. It upgrades to a full TTY automatically. It shows you ready-made payloads without you having to enter your own IP. It lets you upload/download files and even has a module to automatically upload winPEAS/linPEAS/etc. Really, there's no reason not to use it right from the start.

- **Build your own cheat sheet.** I suggest starting from zero. You have to know how to navigate your cheat sheet and understand the commands in it, and that's not possible by cloning or even buying someone else's.

- **Take breaks during your exam!** Go to the toilet, grab a coffee and/or water, just stand up and move. The proctor doesn't care how many breaks you take. Use them to clear your head!

- **Skip Metasploit.** I didn't use msfconsole at all (except in the course content). In the exam, Metasploit (msfconsole, Meterpreter, exploit and auxiliary modules) may only be used against one single target machine. Using msfvenom to generate payloads is fine. Since I didn't want to waste that one shot, I tried to avoid Metasploit completely. That worked for me.

- **Use BloodHound.** It comes in handy for the AD set, especially when you're stuck. The suggested exploitation steps always worked for me.

- **Keep your Kali VM clean.** At first I thought I was being smart by collecting every exploit I could find and regularly used, and putting them on my Kali VM so they'd be ready to go. That works, but of course for the report you have to note down where each exploit came from. That's why I decided to keep the Kali VM clean and research exploits just in time.

## Would I do it again?

Yes. I think the OSCP is essential if you're into pentesting / red teaming. But it's not enough to stop there. My journey will go on — maybe with a cert that comes with a coin...

If you have any questions about the OSCP, your preparation or the exam, feel free to [reach out](/impressum/). I'm happy to help!

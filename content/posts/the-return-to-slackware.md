---
title: "The Return to Slackware"
date: 2026-12-01T22:11:28+02:00
author: "Mats Hellman"
description: "Returning to the first distro I ever really used "
draft: false
toc: false
images:
tags:
  - slackware
---

The year was 2002, my brothers friend came over with a cd containing Slackware 9.0 (I think). Our plan was to install Slackware on my awfull Compaq PC and get the internal Windows ADSL modem working on the computer. I think John sat there for 6 hours before we had the install done and we were connected to the internet. 

What a feeling.

A year earlier I bought a magazine in a cornerstore and it contained a Finnish Linux distribution, I can't remember the name anymore but it used RPM's to manage packages and during the installation you could slap Bill Gates who tried to run and install Windows on all PC:s. Times were different, but I was hooked.
I never got it to work properly but it still gave me the spark to get John to install Linux on my PC.

## Linux journey

So there I was, with my first working Linux installation that actually got me on the internet with the ADSL connection. Everything was new, I read documentation in Slackware, set up Apache, BIND, Samba for my Windows devices. Man those were the days.

I found an old Cyrix desktop with a 120MHz CPU that became the home server, my first homelab. It ran the full stack, Apache, Bind, Postfix for mail and Squirrelmail for webmail. I was so struck with how much you could actually build with an old PC and a ever growing interest in IT.

During the first years I tried everything and I mean everything. I ran Redhat 7.2, 8.0 and I think 9.0. I tried Debian, back to Slackware and a lot of other distros I can't remeber as well.
After distrohopping a while I found [Gentoo](https://www.gentoo.org), what a rush, everything was compiled, setting up services was just like in Slackware, by modifying text files. I was hooked, the forums were a inviting place for a young man just starting his journey in Linux and I spent *alot* of time compiling packages and enjoying portage and the fact it was able to resolve dependencies. I was active on the forums, helping others with their issues and building my own servers at home, at this point I think I had 4 servers (Old HP / Compaq Pentium 3 servers) running in my aparment. 

I had the knowledge of running servers and I took care of IT at the place I was working at the time, nothing big but we had a Microsoft Windows Active Directory setup and we were using an Gentoo server for email. The server was using Postfix, Squirrelmail and I build my own identity management in PHP to manage email users. That server ran for several years without a single issue. 

This went on until 2006 when I got my first full time IT job, I still played around with Linux but had to use Windows and learn it as well.

## Venturing away from Linux

After my first 5 years in IT I decided it was time to become a consultant, I had been working on Windows and especially Windows client management with System Center Configuration Manger 2007 for a while at this point, so that's what I started doing as a consultant. Fast forward a year and I was working for Microsoft as a PFE supporting organisations in EMEA with ConfigMGR and Windows. I did not do anything with Linux until around 2018.

## i3wm

I watched a presentation, Jessie Frazell who ran containers on her laptop for every piece of software and she used i3wm. At this point I was still working at Microsoft but I just had to try Debian and i3wm on a old Lenovo X1 Carbon. Everything came back to me, the simplicity of the operating system, how much fun it was configuruing and maintaining, a fresh wind in all my Microsoft work. This was the turning point for me.

## Arch, Ubuntu, Fedora and the spins

After 2018 I started using Linux again, not on my main rig but here and ther. I left Microsoft in late 2018 and after that Linux became a normal thing at home. I setup a homelab again and started creating Virtual Machines for different tasks. Arch has ever since been my distro, I use Ubuntu in server and I have tried Fedora on my desktop but it never stuck, I always went back o Arch for the simplicity and because I understood it.

## Slackware 15.0

The year is now 2026, I've used Arch Linux on my main gamining desktop for over 4 years now and havent had any issues running the games I play on Linux. During the last weeks I had a video in my youtube feed showing Slackware. I just had to try it out, would it fit my use today and has it changed at all.
Slackware 15.0 has only been on my desktop for a few days now but the my tools are working, I got my games running on it and using the 6.18.65 kernel I haven't had a single issue with nVidia drivers or anything else for that matter.

![Slackware 15.0 desktop](/images/slackware-1.12.26.png)

It took me less than an hour from getting the ISO to having a setup with nVidia drivers and my own kernel. And how cool is it to be able to come back to Slackware all theese years later. The system still feels like home, I like the simplicity of Slackware. Time will tell how long I will stay on Slackware, or will I eventually go back to Arch, but for now I enjoy being a "slacker". In my Github I will keep a repo for settings etc in case I ever need to do this again, but for now, Slackware is my home. 



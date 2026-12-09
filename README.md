# hey, i'm cam.

I spend an unreasonable amount of time making operating systems run on things they aren't supposed to.

I'm from Texas. I spend almost as much time working on cars, and at some point the two hobbies started to overlap. I wanted to change how my Infiniti shifted, so naturally I ended up digging through its transmission ROM. More recently, I got macOS running on a Raspberry Pi.

I play clarinet, flute and saxophone, too. Currently trying to get through Doppler without running out of breath. I also grow papaya and citrus trees.

[𝕏 @camtheclarinet](https://x.com/camtheclarinet) · [Email me](mailto:cameron.paynevmware@gmail.com) · [What I've been committing](https://github.com/Cam396?tab=overview) · [Pull requests](https://github.com/pulls?q=is%3Apr+author%3ACam396) · [Sponsor](https://github.com/sponsors/Cam396)

## currently: making a Pi into a Mac

<a href="https://github.com/Cam396/ProjectMalum"><img align="right" width="320" src="https://raw.githubusercontent.com/Cam396/ProjectMalum/main/docs/assets/pi5-macos27-desktop.png" alt="Project Malum desktop capture"></a>

**[Project Malum](https://github.com/Cam396/ProjectMalum)** started as an experiment with ravynOS and Apple's userspace. It has since evolved into a bare-metal macOS port for non-Apple ARM64 hardware.

It now boots macOS on a physical Raspberry Pi 5, with a working Aqua desktop, custom BCM2712 drivers, ARM64 instruction translation, native networking and hardware-accelerated Metal on VideoCore VII.

The part I'm most interested in is the GPU. I want to get as close as possible to the performance the same hardware would have under Linux. Getting a desktop on screen was only the beginning of that problem.

Apparently, quite a few other people wanted to see this happen too.

[Source](https://github.com/Cam396/ProjectMalum) · [Porting guide](https://github.com/Cam396/ProjectMalum/blob/main/docs/MACOS-27-PI5-PORTING-GUIDE.md) · [GPU demo](https://github.com/Cam396/ProjectMalum/blob/main/docs/assets/malum-v3d-3d-hw.png) · [Roadmap](https://github.com/Cam396/ProjectMalum/blob/main/ROADMAP.md)

<br clear="both" />

## a few things I've made

<a href="https://github.com/Cam396/aurade"><img align="right" width="215" src="https://raw.githubusercontent.com/Cam396/aurade/main/assets/aurade-banner-1.3.2.png" alt="AuraDE artwork"></a>

**[AuraDE](https://github.com/Cam396/aurade)**

I wanted the ChromeOS desktop on Arch, with pacman and control over the underlying system. Real Ash, local accounts, Android apps, and no required Google account.

You can [download the ISO](https://github.com/Cam396/aurade/releases/latest) and run it in a VM.

<br clear="both" />

**[The CG401 project](https://github.com/Cam396/fx45-re5r05a-tcm-cg401)**

My 2004 FX45 has a five-speed automatic controlled by a Bosch GS19. I wanted to know exactly what the factory computer was doing during a shift. I've mapped 422 calibration items so far, including shift schedules, pressure and torque management. The [plots and reports](https://github.com/Cam396/fx45-re5r05a-tcm-cg401/tree/main/img) are probably my favorite part of the repo.

**Project GOAT**

An experiment in training small models to work on kernels and firmware. I'm interested in what happens when you evaluate them on code that actually compiles and runs, rather than just on how convincing their answers sound.

**LG Gram / Tiger Lake Hackintosh**

Got macOS running properly on a Tiger Lake LG Gram. My mom now uses it as her daily computer without issues.

Probably my most practical project, considering someone other than me actually uses it every day.

## patches I've sent upstream

- **[Snapintosh](https://github.com/Snapintosh/Snapintosh):** ARM64 hypervisor work; [DVFS](https://github.com/Snapintosh/Snapintosh/pull/2), [ID registers](https://github.com/Snapintosh/Snapintosh/pull/3) and [other patches](https://github.com/Snapintosh/Snapintosh/pulls?q=is%3Apr+author%3ACam396).
- **[sharpness6](https://github.com/mastery3/sharpness6):** [v2.0.0 overhaul](https://github.com/mastery3/sharpness6/pull/20). One shared codebase across 19 Minecraft versions.

## things I'll get back to eventually

**DarwinGTS3** · *Paused, still a work in progress*

iPadOS 16 on a Samsung Galaxy Tab S3. Got GPU acceleration and roughly 20 FPS. Getting to 60 FPS turned into a fight with WindowServer, storage latency and a very hot Snapdragon 820.

It's not abandoned. Malum just happens to be consuming most of my time at the moment.

**The Architect's Wilderness**

A Godot experiment: a puzzle game built around musical intervals, frequency modulation and thermodynamics. A slightly different kind of rabbit hole.

## the stuff that didn't go to plan

A few detours from older projects:

- **Early macOS on Pi experiments:** Tried trap-and-emulate before going down the static binary translation route. More than five minutes of waiting, and still no WindowServer. Part of what eventually became Malum.
- **Nuclear Overwatch:** An older project with a terminal UI that would start a session and immediately exit. The Python module was missing its entry point. Not quite the sophisticated failure I was expecting.

Not every experiment works, but some of the unsuccessful ones end up being the most useful later.

## the garage

| | |
| :--- | :--- |
| 2021 Infiniti Q60 Red Sport 400 AWD | ~470 whp on ethanol; track days and too much time looking at logs. |
| 2004 Infiniti FX45 | VK45DE, RE5R05A; the reason I started mapping a transmission controller. |
| 1999 Ford Expedition | Old EEC-V PCM, big tires. Another firmware rabbit hole. |

At some point, modifying cars turned into reverse-engineering the computers inside them.

## currently on my music stand

I'm working on **Franz Doppler's *Fantaisie pastorale hongroise*, Op. 26** on flute. [Score on IMSLP](https://imslp.org/wiki/Fantaisie_pastorale_hongroise%2C_Op.26_%28Doppler%2C_Franz%29)

I'm always looking for more clarinet repertoire, especially pieces with the same kind of character as Doppler's fantasy. Send me recommendations if you play.

## keeping the experiments going

Most of what I build eventually requires another questionable hardware purchase.

If you find my work interesting and want to help fund the hardware, testing, and infrastructure behind it, you can [sponsor my work on GitHub](https://github.com/sponsors/Cam396).

Everything stays open.

## lately on github

<a href="https://github.com/Cam396?tab=overview"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Cam396&amp;theme=github_dark"><img width="100%" alt="Cam396's contribution history" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Cam396&amp;theme=github"></picture></a>

<details>
<summary>More stats</summary>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Cam396&amp;theme=github_dark"><img width="48%" alt="GitHub statistics" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Cam396&amp;theme=github"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Cam396&amp;theme=github_dark&amp;utcOffset=-6"><img width="48%" alt="Commit activity by hour" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Cam396&amp;theme=github&amp;utcOffset=-6"></picture>
</p>

</details>

If you're doing something similar, or have a piece of hardware nobody has figured out yet, [get in touch](mailto:cameron.paynevmware@gmail.com).

The stranger the project, the more likely I am to be interested.

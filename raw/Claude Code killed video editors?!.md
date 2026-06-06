---
title: "Claude Code killed video editors?!"
source: "https://charliehills.substack.com/p/claude-code-killed-video-editors"
author:
  - "[[Charlie Hills]]"
published: 2026-05-30
created: 2026-06-06
description: "How I edit every YouTube video with Claude Code"
tags:
  - "raw"
---
Last week I asked if you wanted my Claude Code video editing workflow. 102 of you voted. 91% said yes.

![](https://substackcdn.com/image/fetch/$s_!Njdl!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F14d8c328-d85f-4c7d-ae75-2385ebec7203_1122x664.png)

To the 9% who said no or wanted a different topic, sorry.

What do you want to see in next week's newsletter? Vote below. If it's not listed, reply to this email and tell me what you want featured instead.

POLL

### What do you want to see in next week's newsletter?

How to scale on IG with AI

Claude directory resource hub

How to use Claude + NotebookLM

Something else (reply or comment)

276 VOTES · 18 HOURS REMAINING

For everyone else, here it is.

If you've been holding off on YouTube because editing is too much hassle, this is for you. The pipeline took my channel from **zero to 3k subscribers and 350k+ views**.

![](https://substackcdn.com/image/fetch/$s_!nSGt!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa285866-bd2c-4ba0-8b2f-8e68210dc7a0_2422x1196.png)

**I’m not a full-time YouTuber. I record, hand the edit to Claude, and publish.**

If editing is the thing stopping you from starting a channel, this removes it.

If you want to see this in action, I recorded a YouTube video walking through the whole pipeline end-to-end.

![](https://www.youtube.com/watch?v=xByc_UCEr-8)

Today I’m giving you the entire setup.

Six steps:

1. Install the tool
2. Drop in your brand kit
3. Drop in the catalogue
4. Record and edit your video
5. Preview, then final render
6. Generate the thumbnail

Claude returns a finished YouTube video.

If you are new here, welcome. If you have been reading for a while, thank you. Your subscription is what keeps these issues going.

---

## What HyperFrames is

HyperFrames is HeyGen’s open framework for **turning HTML into video**.

1. You write the brief
2. Claude reads it and writes the HTML
3. HyperFrames renders the output as a video

![](https://substackcdn.com/image/fetch/$s_!ZYUH!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa69bfc07-b6b1-400f-b6da-f0e0c08e9451_3680x2280.png)

---

## Step one → Install the thing

If you haven’t installed Claude Code yet, it’s bloody simple. Just follow the setup instructions [here](https://code.claude.com/docs/en/overview) and you’re good.

Once you’ve done that, type this command into the terminal:

```markup
npx skills add heygen-com/hyperframes
```

![](https://substackcdn.com/image/fetch/$s_!4-ty!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5bf75538-68ad-4e48-9779-23b8b5fb493b_2882x1698.png)

This pulls everything Claude needs to write HyperFrames compositions for you.

Now set up a home for your videos. Create a folder on your Desktop called youtube-project. This is where every HyperFrames video you build will live, so it’s worth setting up once.

Open the terminal and move into that folder:

```markup
cd ~/Desktop/youtube-project
```

Then create your first project. The name after init is what the sub-folder will be called, so swap my-video for whatever you want:

```markup
npx hyperframes init my-video
```

![](https://substackcdn.com/image/fetch/$s_!y8GS!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa7963091-807e-4d76-bcce-a8b9e69554a3_1384x994.png)

In 20 seconds you’ll have a starter folder.

Only two of them matter to you:

1. **CLAUDE.md**
2. **AGENTS.md**

These tell Claude how HyperFrames works before you give it a single prompt.

The other three are the project skeleton:

\- A sample composition (index.html)  
\- A meta file (hyperframes.json and meta.json)  
\- A package script (package.json)

![](https://substackcdn.com/image/fetch/$s_!unU7!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F858c1fc0-3dcc-41fc-8d4e-c7ecfcdc9c66_1206x992.png)

---

## Step two → Drop in your brand kit

**This is the most important file in the pipeline.** It keeps every video on-brand without you rebuilding the look each time.

You don’t write anything new. You give Claude what you already have.

A few ways to do it:

1\. Drop in your brand guide as a PDF  
2\. Drop in a few past designs you’ve made  
3\. Paste your website URL and let Claude pull the style  
4\. Write a short markdown file with your colours and fonts

Any of these work. Claude reads them before writing a single line of HTML.

Mine is the brand guide I already use for everything else. It covers:

\- My full colour system and hex codes  
\- The exact fonts I use everywhere  
\- My visual rules and brand styles

I drop the file in. Claude treats it as the **source of truth.**

![](https://substackcdn.com/image/fetch/$s_!_1dy!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4830da0c-6ed5-4b38-96f7-26e6cce6712e_1384x994.png)

Every render snaps to the same colours and fonts. The brand drift you get from editing each video by hand stops the day this file lives in the folder.

Set it up once. Every future video reads from it.

---

## Step three → Drop in the catalogue

This one’s a one-off setup. Do it once per project and forget it.

HyperFrames ships a public catalog of more than **80 pre-built blocks.**

![](https://substackcdn.com/image/fetch/$s_!vMYW!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd3d9ca72-1c2b-4245-86a4-405dda1730d4_3680x2280.png)

Open Claude Code inside your project folder and paste this:

```markup
Read https://hyperframes.heygen.com/catalog/ and install every block
and component in this project.
```

Claude reads the catalogue, runs the installs, and reports back.

Set this up once. Every future video inherits it.

---

## Step four → Record and edit, then hand it over

This is the part most people overcomplicate. They think AI video editing means writing elaborate prompts. **Mine is one tool and three words.**

I record straight into Tella. It’s a browser-based screen and camera recorder (not sponsored, but I recommend it).

Before Claude touches anything, I do the editorial work myself in Tella:

\- Cut out the filler words and dead air  
\- Set the full-screen and talking-head layouts  
\- Lock down the structure and running order

It does this pretty seamlessly. I review the cut, make any tweaks, export, and drop it into Claude Code.

![](https://substackcdn.com/image/fetch/$s_!dg3F!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Feccc8937-dc91-4937-a6e0-f453df81e246_3544x1982.png)

Claude Code can do the cutting too. If you don’t want to install another app, download **video-use.** It’s a free, open-source repo. You drop your footage into a folder, and Claude does the edit for you.

Repo lives here: [https://github.com/browser-use/video-use](https://github.com/browser-use/video-use)

![](https://substackcdn.com/image/fetch/$s_!QDBx!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F929dfaef-512e-4d68-9ac6-33ec81db616f_3680x2280.png)

Because I record in Tella, I prefer to cut there.

Once your video's cut, the instruction to animate and edit it in Claude is genuinely this short:

> Edit this video.

That’s it. Claude reads your brand kit, writes the HTML, and styles the whole video.

![](https://substackcdn.com/image/fetch/$s_!YD7G!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7a3a02ca-ef97-413c-9e73-84de67c7f830_1510x938.png)

---

## Step four → Edit in the browser, then render

If you want to make changes. You don’t render over and over. Rendering is the slow final step. **You edit first, in the browser.**

Open the editor:

```markup
npx hyperframes preview
```

A full visual editor browser window opens with a timeline, layers, and a design panel.

![](https://substackcdn.com/image/fetch/$s_!Ldcl!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac1d22e7-4514-4252-9070-08eca61557e7_3640x2240.png)

Two ways to work in it:

1\. Tell Claude in natural language to make edits  
2\. Click any element in the editor and change it by hand

That second option is the part I underestimated.

If Claude gets a scene 90% right, you don’t have to describe the last 10%. You click the text, change the colour, resize it, drag it, retime it. Like a normal editor.

For bigger moves, you talk to Claude:

\- Make the title twice as big and swap to dark mode  
\- Add a new scene after the intro with three bullet points  
\- Restyle the whole thing to feel calmer and more premium

Claude rewrites the HTML, the editor updates, you look again. Small fix, do it by hand. Big change, ask Claude. Repeat until it’s right.

Only when you’re happy do you render:

```markup
npx hyperframes render
```

This is the part that takes a few minutes.

HyperFrames runs the composition and outputs a finished MP4. The whole pipeline runs **between 10 - 30 minutes** on my MacBook. Most of that is the final render.

![](https://substackcdn.com/image/fetch/$s_!lWws!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04c5a52a-8638-4fa9-8ab0-bd8ab6c464e9_1384x1078.png)

---

## Step five → Generate the thumbnail

**Thumbnails kill more videos than scripts do.**

So here’s the workflow I use to build them:

1. Pick five YouTubers whose thumbnails you’d kill for
2. Connect the Apify MCP server to Claude Code
3. Ask Claude to scrape every thumbnail from those five channels
4. Get Claude to analyse the patterns across the top performers
5. Upload a photo of yourself
6. Generate thumbnail variations using the Gemini API

Claude looks at face position, expression, font choice, colour blocks, and text length. Then it tells you the format that wins in your niche.

Here’s an example output I now generate from this system:

![](https://substackcdn.com/image/fetch/$s_!09YW!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4c37c22-b7d8-4873-9931-ccb26f0c1dd9_1376x768.png)

Generate three variations. A/B test them. Ship it.

---

That’s the full pipeline. Footage in, finished video and thumbnail out.

Every piece of content that ships from my operation is made this way now. The infographics you see on LinkedIn, the carousels, the YouTube videos. All of it runs through Claude Code.

That’s the whole content machine.

Running every step by hand each week adds up.

So I built an agent team that does the whole thing for me.

![](https://substackcdn.com/image/fetch/$s_!HF04!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa7f6ded-a3ca-4520-a5ab-07882af536d9_2350x1106.png)

If you want it, sign up for [Claude Content Engine](https://charliehills.io/join-the-waitlist). I’m giving away the exact pre-configured workflow there. You install it on your machine and it does all of this for you, and a lot more.

---

### Did Claude Code kill video editors? Maybe.

It’s the kind of clickbait hook you scroll past every day, and most of the time it’s BS. But this one might be real. **In my case it already happened. I record, Claude edits, I publish.**

*Stay curious, stay human, and stop scrubbing timelines by hand.*

Charlie

![](https://substackcdn.com/image/fetch/$s_!u59s!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F80eb3b31-ee0b-4f68-9be8-ebc8ebd7d2b8_1080x420.png)

---

### In partnership with Stanley

I get asked how I grew my LinkedIn more than almost anything else.

[Stanley](https://stanley.stan.store/?ref=charlie-hills&utm_source=linkedin&utm_medium=newsletter) is part of the honest answer.

It learns your voice from your past posts, turns your raw ideas into posts that actually perform, and shows you which ones drove follower growth so you do more of what works.

It’s one of the few tools I’d put my name next to.

If LinkedIn growth is on your list this year, [start here.](https://stanley.stan.store/?ref=charlie-hills&utm_source=linkedin&utm_medium=newsletter)

Not convinced? [Click the image](https://www.linkedin.com/posts/charlie-hills_stanleypartner-activity-7463166739766366208-pzw2?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAClbzBoBOVybKu5qmnUEkKOD_KhMrJJLJpo) below to get my LinkedIn framework for going viral with [Stanley.](https://stanley.stan.store/?ref=charlie-hills&utm_source=linkedin&utm_medium=newsletter)

![graphical user interface, application](https://substackcdn.com/image/fetch/$s_!sDNb!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3a293e6e-e2a0-4c7f-976f-b60d964ada27_1080x1350.jpeg)

graphical user interface, application

---

## Ways we can work together

**[Become a Paid Subscriber](https://charliehills.substack.com/subscribe?plan=paid)**: Get full access to every past issue of MarTech AI and support future ones.

**[Claude Content Engine](https://charliehills.io/join-the-waitlist):** The Claude engine behind 350k+ followers (across socials) and 100 million impressions a year.

**[AI Second Brain for LinkedIn](https://tally.so/r/GxB0dL)**: Built on my methodology and frameworks. Learns your voice and builds your content strategy. Waitlist open.
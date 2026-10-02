+++
date = '2026-08-20T09:00:00+01:00'
draft = true
title = 'How This Blog Is Built'
+++

I've wanted a place to write up the projects I work on for a while, and I finally got round to setting one up. Figured the first post might as well be about the blog itself, since the setup was a small project in its own right.

inspired by Simon Willis one post on blogging and with how easy it is to get started now, i thought I'd set myself up with a blog. I've wanted to for a wh8le to have somewhere to write up 
 my various experiments and random thoughts. also as a good way of exercising the writing part off my brain

Itsaslo easy to do. I have had the general structure in my head for ages. 
I've had an agent initialize a repository and set up pipelines to getme90%  there. All that's left is to hook it up to my long dormant vanity domain and write some content

Despite the temptation I'm not going to let ai do any writing or me. There's some uncanny creepily cheery quality about ai write content and it defeats the purpose of having the site. 

Static content is simple. Less to go wfong
 Can easily switch fomat. Can use any editor I want anywhere any device. Git gives megoidversion control branching and history

Gone with azurestaticweb appsfreetier for cost reaons




The short version: it's a static site built with Hugo, hosted on Azure Static Web Apps, deployed automatically from GitHub whenever I push a new post.

## Why static

I didn't want to run a server, manage a database, or deal with updates and security patches for something that's just going to be text and the odd image. A static site generator spits out plain HTML/CSS at build time, so there's nothing to maintain and nothing to get hacked. Hugo does that job - point it at some markdown files and it builds the whole site in well under a second.

I looked at things like Ghost and WordPress too, but they're overkill for what's basically a personal notebook. Hugo felt like the right amount of tool.

## The theme

I'm using a theme called Bear Cub, which is a Hugo theme modelled on Bear Blog - plain text, no clutter, dark by default. I tried a couple of others (PaperMod being the obvious modern-blog choice) but kept coming back to something that just gets out of the way of the writing. I've tweaked a few bits of it already - the homepage now shows post previews rather than being blank, and I've cut a couple of theme defaults I didn't want.

## Hosting and deployment

The site is hosted on Azure Static Web Apps, on the free tier. For a low-traffic personal blog it costs nothing, which was a big factor - I didn't want a recurring bill for something that's essentially a hobby.

Deployment is via GitHub Actions. I push to the repo, a workflow builds the site with Hugo and pushes the output to Azure. It sounds simple and mostly is, though getting it working took a bit of trial and error - Azure's default build process doesn't really know what to do with a Hugo site that pulls its theme in as a git submodule, so I ended up writing the GitHub Actions workflow by hand rather than using the auto-generated one.

{{< mermaid >}}
graph TD
  A[Local machine] -->|git push| B[GitHub]
  B -->|on push| C[GitHub Actions]
  C -->|deploy| D[Azure Static Web Apps]
{{< /mermaid >}}

Not a lot to it - that's really the whole pipeline.

## What's next

Nothing fancy planned - just more posts, mostly write-ups of whatever I've been building. Might add a custom domain at some point rather than the default Azure URL, but that's a later problem.

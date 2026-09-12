+++
date = '2026-08-20T09:00:00+01:00'
draft = true
title = 'How This Blog Is Built'
+++

I've wanted a place to write up the projects I work on for a while, and I finally got round to setting one up. Figured the first post might as well be about the blog itself, since the setup was a small project in its own right.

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

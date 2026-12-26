---
title: SmllR
description: A URL shortener and pastebin built as microservices with Spring Boot, Node.js, React, MongoDB, Redis and MySQL.
date: 2022-01-15
status: Archived
stack: [Spring Boot, Node.js, React, MongoDB, Redis, MySQL]
repo: https://github.com/Enforc3rr/SMLLR
featured: true
---
<!-- This file is the source of the project page on dev.prateekkumar.online. Edit it here; the site picks up changes once a day. -->

SmllR is a URL shortener and a pastebin in one app. I built it to practice the classic URL-shortener system design question with real services.

![The SmllR home page](OtherStuff/SmllR1.png)

## What it does

- Turns long URLs into short links you can share.
- Stores Markdown snippets and gives each one a link, like a pastebin. This part is called ShareBin.
- Expires links after about ten visits and puts their keys back in the pool.

## Architecture

![Both services take their keys from one key generation service](docs/project-architecture.svg)

- A Node.js service generates a random key every minute, stores it in MongoDB and keeps a small batch ready in Redis, so handing one out doesn't wait on MongoDB.
- Two Spring Boot services, one for links and one for snippets, each store their data in MySQL.
- A link moves into Redis on its fifth visit, and its click count is then updated in the background. In my measurements that cut the response time to about a sixth.

---
layout: post
title: "Auto Code Review Fix Agent"
permalink: /_posts/AutoCodeReviewFixAgent
---

I create this [auto code review fix agent](https://github.com/tsujie/auto-codereview-fix)

Automated review-fix loop that invokes the code-reviewer skill via the OpenCode CLI, parses critical/major issues from the review output, generates minimal fixes via direct LLM calls, and applies them locally. Repeats until a fresh validation review confirms no issues remain.

All changes stay local — nothing is pushed to remote.

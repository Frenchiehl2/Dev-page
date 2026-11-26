---
title: SAV "Jovanka Bončić"
summary: The website of SAV "Jovanka Bončić", an association of Serbian students and academics in Germany. A server-rendered Angular site in English, German and Serbian, with a PostgreSQL backend that pulls news articles from a shared Google Drive folder.
tags: [Angular, TypeScript, PostgreSQL, Docker]
role: Sole developer
year: 2026
url: https://savjovankaboncic.org/
---

SAV "Jovanka Bončić" is an association of Serbian students and members of the academic community in Germany, started by students from TU Darmstadt and Goethe University Frankfurt. It is named after Jovanka Bončić-Katerinić, who in 1913 became the first woman in Germany to earn an engineering degree, at the Technische Hochschule Darmstadt. The website and its backend were built single-handedly, from the first commit to the live site.

The site is an Angular 22 application without zone.js, rendered on the server for every request in English, German or Serbian. The visitor's language is remembered in a single cookie, so every page arrives already translated, with no flash of the wrong language. Each page keeps its text in Markdown files beside it, one per language, so the association can change wording without touching code.

The news page is backed by PostgreSQL, but editors never see the database. They write articles as Markdown in a shared Google Drive folder, one folder per article with its translations and images, and the server mirrors that folder into the database every few minutes in a single transaction. It reads Drive through the official API and falls back to the folder's public share link when no key is available, downloads only the images whose checksum changed, and skips a malformed article with a warning instead of failing the whole sync. A missing German or Serbian translation falls back to English, and the database itself enforces that every article has one.

In production the database runs in Docker, reachable only from the server itself, and the site logs in with an ordinary role rather than a superuser. A one-command setup script, a native fallback for machines without Docker, and a self-contained build that ships the database files next to the server keep it easy to deploy and hand over.

The look follows the namesake's profession: architectural line drawings in the corners, ornamental dividers, a background of pencilled words over archive photographs, and light and dark themes. The handwritten font was extended by a script to add the Serbian letters č, ć and đ it lacked. On phones the animated layers stand down, and the page shell hydrates in stages, so the first paint stays fast.

<a href="https://savjovankaboncic.org/" target="_blank" rel="noopener">Visit the site</a>

## Highlights

 - Server-side rendering with Angular 22 in three languages
 - Google Drive to PostgreSQL content sync, so editors need no code
 - English fallback for missing translations, enforced by the database
 - Docker deployment with a one-command setup and a self-contained build
 - Staged hydration and phone-specific optimizations

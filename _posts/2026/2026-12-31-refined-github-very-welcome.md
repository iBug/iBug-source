---
title: "“Feel free to send a PR” — Refined GitHub closed mine and blocked me"
tags: open-source
redirect_from: /p/81
---

Today I saw the best open-source maintenance practice I've seen in a decade — too good to miss.
<!-- I'd call it **3A-practice: Arrogance, Authoritarianism and Absolutism**. -->

It happened on [Refined GitHub](https://github.com/refined-github/refined-github), a browser extension that tweaks GitHub's interface.

While browsing the [OpenZFS source code](https://github.com/openzfs/zfs/blob/6a25950e72962f9e8def71504c4a43a13baa87d0/module/os/linux/zfs/zpl_file.c#L1230), I noticed that turning on the feature `show-whitespace` broke the code alignment.

## So I filed an issue

On May 8, 2026, I opened [issue #9386](https://github.com/refined-github/refined-github/issues/9386) for Refined GitHub indicating that this is a bug.

The maintainer, **@fregante**, closed the issue as “not planned” as quickly as they could, citing:

- That the code didn't line up either way on their browser (they set tab width to 2, which is fine as a personal taste).
- That "tabs are not expected to align".
- That "the linked code expects 1 tab = 8 characters, disregarding the entire purpose of tabs (i.e. their flexibility)".

Among their disregard was this:

> If you want to look into a fix, feel free to send a PR.

After two more rounds of back-and-forth, the maintainer stopped responding, leaving the issue closed.

## So I sent a PR

On December 30, I submitted [pull request #10525](https://github.com/refined-github/refined-github/pull/10525).
It was a simple line of CSS.

The maintainer closed the PR, again as fast as he could.
His first reply began with “It doesn't work,” repeating his screenshot from the linked issue, then closed the issue and blocked me.

Six minutes later, he came back recommending changing the ZFS source to use spaces for alignment, commenting on ZFS's convention:

> Well, duh, that's a bad assumption since tab is variable, right?

Then deleted both the issue and the PR.

## Bottom words

This is the greatest absolutism I've seen in the open-source community, particularly for such a popular browser extension.

The maintainer needs to be reminded about the [Tab character](https://en.wikipedia.org/wiki/Tab_character), quoting Wikipedia:

> In practice, settable **tab stops** were rather quickly replaced with fixed tab stops, de facto standardized at every multiple of **eight characters horizontally**, [...]

After all, it was too late for me to note near the end of Refined GitHub's README:

> We're happy to receive suggestions and contributions, but be aware **this is a highly opinionated project**. [...] That being said, **we're open to discussing things**.

It's up to the readers to decide which statement is more accurate.

## Appendix I - Original issue 9386

**May 8, 10:44 — iBug**, opening the issue:

> `show-whitespace` injects extra space characters where there isn't, breaking horizontal alignment of code.
>
> `show-whitespace` off:
>
> ![](https://image.ibugone.com/github/refined-github/assets/6596dac1-01f1-4f46-8edc-cd9a70aaed95.png)
>
> `show-whitespace` on:
>
> ![](https://image.ibugone.com/github/refined-github/assets/d49a24ce-5931-4ca1-ac3e-a85d56448038.png)
>
> Note how L1231 comes with a few extra spaces, as well as subsequent lines.

**May 8, 11:24 — fregante**, closing the issue:

> Screenshot without Refined GitHub
>
> ![](https://image.ibugone.com/github/refined-github/assets/130a5b89-94f9-42e7-a61e-2844df34ba61.png)
>
> [Tabs are not meant to be used like that for alignment.](https://lea.verou.me/blog/2012/01/why-tabs-are-clearly-superior/)
>
> Th highlighted line has two tabs and two tab arrows are shown. I don't see any issues here. Your browser happens to align the signs only because it matches the code author's intended "tab size", most people don't use 8-character tabs and already see the code misaligned.

**May 8, 12:33 — iBug**:

> @fregante The problem is, the first tab after code shouldn't be a full 8-character tab. It is intended to move the cursor to the next *tab column*, like this:
>
> ![](https://image.ibugone.com/github/refined-github/assets/86121699-695b-498e-bab0-4b72d2aa7e3e.png)
>
> `show-whitespace` causes every tab to be a full 8-ch tab, thus breaking the alignment.
>
> Also there are spurious spaces after the next tab on L1231 (which aren't present in the source code).

**May 8, 12:49 — SunsetTechuila**:

> This is a valid issue

**May 14, 11:35 — fregante**, an invitation to submit a PR:

> Please don't tag me again. If you want to look into a fix, feel free to send a PR. As far as I'm concerned:
>
> - tabs are not expected to align, in fact they do not in my browser even without Refined GitHub; if they do, it's entirely coincidental. The linked code expects 1 tab = 8 characters, disregarding the entire purpose of tabs (i.e. their flexibility)
> - even if you can select "extra space" in the line, this doesn't make any practical difference:
>
>   - Refined GitHub renders 2 tab characters
>   - if you copy-paste the code into your editor you still get 2 tab characters

**May 14, 11:44 — iBug**:

> This is incorrect. Tabs are expected to move the cursor to the next "tab stop" column, not a replacement for an equal number of spaces. This is what I am looking for a fix for.
>
> Also, the extra spaces are doing more harm visually:
>
> ![](https://image.ibugone.com/github/refined-github/assets/eb970611-be10-493a-aa35-c723aa851325.png)
>
> So at least this issue should be reopened as it tracks a real bug, not something entirely a personal taste.

**June 12, 20:10 — iBug**, the last comment:

> @fregante Sorry for having to ping again. May I request that this issue be reopened (and hopefully tagged as `help wanted`) so it gets more attention?

(*No more activity, issue deleted on December 30.*)

## Appendix II - The pull request 10525

![](https://image.ibugone.com/github/refined-github/10525.jpg)

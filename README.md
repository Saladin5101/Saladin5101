# Part Start: Copyright Notices
Copyright (C) 2026 Saladin5101
```
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3
or any later version published by the Free Software Foundation;
with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
A copy of the license is included in the section entitled "GNU
Free Documentation License".
```
(This section has been moved into `LICENSE` file)

# Part I: Who Is Saladin5101
I'm a Chinese and writing many work-side projects. 

Currently, my work is primarily focused on [BSDNetworking](https://github.com/Saladin5101/BSDNetworking) 
and [E-comOS](https://github.com/e-comos). 

As for other work-side projects, I'm open to receiving input and suggestions from anyone,
and will incorporate any parts that are reasonable. 

My typical response time is **between 2 and 48 hours**; 
if I still have't replied to your message after this period, try sending an email to this address:
```
	saladin510@outlook.com
```
# Part II: What I Love
## Coding Style
> First off, I’d suggest printing out a copy of the GNU coding standards, and NOT read it. Burn them, it’s a great symbolic gesture.
>
> -- *Kernel Coding Style Guide, of Linux*(In the text below, this source is designated as Alpha.)

Regardless of how elegant others might claim the Allman style—or any other style—to be, I stick with 1TBS. 

As the name "1TBS" (**One True Brace Style**) implies, the opening brace must always stay on the same line as your control-flow statements, 
function definitions, or whatever else it happens to be attached to.

> Tabs are 8 characters, and thus indentations are also 8 characters. There are heretic movements that try to make indentations 4 (or even 2!) 
> characters deep, and that is akin to trying to define the value of PI to be 3.
>
> -- Alpha

I'm a lover of tab. In any case, limiting the width of a tab is not particularly useful, as tab widths can be adjusted arbitrarily; 
a tab that represents 4 spaces on my computer might appear as 8 spaces on someone else's (depending on their own settings).

> [!CAUTION]
> Note the differences between the standard K&R style and 1TBS.
>
> The standard K&R style—as demonstrated by Dennis and Brian—does not place the opening brace for a function on a new line, as shown in the following example:
> ```c
> int foo(const char* input)
> {
> ```
>
> But the real 1TBS looks like this:
> ```c
> int foo(const char* input) {
> ```
> 
> Don't try to conflate them; that would displease Linus Torvalds, and it would displease me as well.

## Editor
### VS Code
I will use VS Code when I need to do some "vibe coding."
> [!NOTE]
> I do not like—and certainly do not recommend—installing the Vim extension for VS Code. 
> At its core, Vim is a command-line tool; if you use a command-line workflow within a graphical user interface (GUI) application, the very advantages of 
> having a GUI are effectively negated.


> [!WARNING]
> One annoying habit of VS Code is that it tends to leave configuration files scattered everywhere—and
> a bad habit of mine is that I never bother to clean them up. So, when you use my projects, please be 
> sure to check which configuration files suit your needs, or simply delete them.


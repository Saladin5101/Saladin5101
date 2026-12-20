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
> At its core, Vim is a command-line tool; if you use a command-line workflow within a graphical user 
> interface (GUI) application, the very advantages of 
> having a GUI are effectively negated.


> [!WARNING]
> One annoying habit of VS Code is that it tends to leave configuration files scattered everywhere—and
> a bad habit of mine is that I never bother to clean them up. So, when you use my projects, please be 
> sure to check which configuration files suit your needs, or simply delete them.

For a long time, VS Code was my primary development tool, even though its debugging capabilities weren't 
as good as those in Visual Studio. 

However, when I switched to a ThinkPad, I felt that VS Code was too bloated and heavy, so I moved to a 
terminal-based editor.

### Vim & Neo Vim
Don’t get me wrong—I’m no Vim expert. The only commands I regularly use are `:w`, `:q`, `:q!`, `:!COMMAND`, 
`:LINE`, and `:Ex`. One of its most distinct advantages is that it doesn’t scatter configuration files all over 
the place (though the `.swp` files are still quite annoying). Granted, Vim doesn’t seem particularly well-suited 
for trackpad use, but without a trackpad (or a mouse pointer), **what need would I even have for a graphical user interface?**

Mouse support is—in my view—Nvim’s standout feature, though it occasionally causes my copy shortcuts to stop working. It would 
be even better if that could be fixed.

If someone asks me to recommend an editor, my top choice is Nvim.

### Xcode
For Swift developers, Xcode is the second-best editor.

Why isn't it the best? Because it’s too severely disconnected from SPM (Swift Package Manager); the two systems operate 
according to their own separate, incompatible logics—which is quite off-putting.

But it’s better than VS Code, because at least it doesn’t scatter configuration files all over the place.
## Language of Coding
> C is a general-purpose programming language with features economy of expression, modern  flow control and data structures, 
> and a rich set of operators. C is not a ``very high level''  language, nor a ``big'' one, and is not specialized to any particular 
> area of application. But its  absence of restrictions and its generality make it more convenient and effective for many tasks  
> than supposedly more powerful.
>
> — *The C Programming Language, 2nd Edition*(In the text below, this source is designated as Beta)

## C - My Favorite Language
There is a reason why I like C.
C is direct, simple, and straightforward; it doesn’t beat around the bush or try to justify things by claiming "this is for your own good." 

It forces you to confront every issue head-on—including the "debugging hell" that comes with it. That is precisely why I like it: as C developers, 
we find both pain and pleasure in what we do.It forces you to confront every issue head-on—including the "debugging hell" that comes with it. 

That is precisely why I like it: as C developers, we find both pain and pleasure in what we do.
## Rust - Do a Choice Between the More Safe and More Free
Rust is a great language; it grants you a tremendous amount of freedom within a safe framework.

This language shows us that many errors could be avoided at compile time, rather than being discovered only at runtime (especially "silent errors").

If it were a bit freer, I would fall in love with it; but we are forced to choose between freedom and security.
## Part III: Projects
I'm working for these projects
- BSDNetworking
- E-comOS
- QuickSky
### If Some Projects No Longer Update
Because I don't have any feedback, so I haven't continue follow them.

If you want me to continue develop them, just open an issue thread and speak the things that you want.
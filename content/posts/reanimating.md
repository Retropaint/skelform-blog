+++
date = '2026-07-16T05:24:40+07:00'
title = 'Re-animating the 2D Skeletal Animation Space'
draft = true
+++

Having played Flash games in the 2010s, I was accustomed to the style and charm
of characters being rig-animated rather than the usual frame-by-frame. Being
your average programmer who could just barely draw up something passable, I
wanted to make rigs and take advantage of procedural animation (characters
looking at any angle, inverse kinematics, etc). This was apparently a big ask,
as every opportunity came with some major caveat.

Let's start with a bit of context; I primarily want to make my games using
[libraries.](https://macroquad.rs) These tend to be very simple frameworks, so
much so that they don't have any [visual editor](https://godot.org) to lay
things out. This is fine as most visual work like
[level design,](https://mapeditor.org) [textures,](https://krita.org) etc. is
done in separate programs. Skeletal animation is no different, but the ecosystem
isn't as bright.

## Illusion of Choice

The 1st option would be [DragonBones](https://dragonbones.github.io)</a> - it's
the most competent while being fully free. It's got inverse kinematics and mesh
deformation; you'd say it's a steal if they weren't outright giving it away!
Unfortunately no one's there to give it out anymore. Scroll down to the bottom
of the barely-working site and you'll see this:

{{< figure src="https://blog.skelform.org/wp-content/uploads/2026/07/image.png" width=500px class="centered" >}}

Even with other signs of life taken into consideration (eg; the
[Twitter account](https://x.com/dragonbonesteam) made in 2020), it's clear that
DragonBones isn't being maintained anymore. You know what <em>is</em>
maintained, however? The subscription-based, web-only, AI-centric animator known
as [LoongBones!](https://www.loongbones.app/) How's that for a juxtaposition?

I would say 'the 2nd option would be...' but the rest of the animators have the
same issue with minor deviations, so I'm lumping all of them in.

Besides DragonBones, the other 'obvious' choice is
[Spine.](https://esotericsoftware.com/) It's the ultimate animator, and I know
it is because it costs almost three times my monthly rent!

{{< figure src="https://blog.skelform.org/wp-content/uploads/2026/07/image-1.png" width=300px class="centered"
    caption="That rent comparison was for $379, by the way" >}}

The Essential version is still a whopping $80. No, it's not worth it just
because the full version is so prohibitively overpriced. The Essential version
doesn't even include meshes, which you could at least get in game engines like
[Godot](https://godotengine.org/) or [Unity.](https://unity.com/)

Speaking of those engines... why not pick them? As mentioned previously, I much
prefer the workflow of simpler frameworks. It's not speculation either - Unity
was my first foray into gamedev and I've outgrown it ever since, and even then
the skeletal animation workflow is surprisingly not as intuitive as you'd hope.

Other options like
[Creature](https://www.kestrelmoon.com/creature/creature2D.html) and
[Spriter](https://brashmonkey.com/spriter-pro/) have similar price issues as
Spine. It's on a smaller scale, but I'm still not paying that much for something
I don't even know will be good to use when the honeymoon phase of a game's
development is over and it's time to start actually making things work.

With all this in mind, I was willing to ignore DragonBones' issues and try it
out anyway - it's fine. The UI is confusing and I didn't get far with my own
characters, but that's because I spent most of my time on the
[runtime.](https://crates.io/crates/rusty_dragonbones)</a> Being acquainted with
the runtime development process gave me a very bright idea:

What if I just... made my own thing?

## The 15th Standard

Now hold on - before you go 'oh boy, here's
[another for the pile,](https://xkcd.com/927/)' hear me out.

DragonBones has more issues than simple abandonment. The editor itself isn't
open-source, and there's no runtime documentation or specification (reading
source code of existing runtimes doesn't count). While people like me could make
said docs, there's nothing stopping the editor's inevitable
[bit rot.](https://en.wikipedia.org/wiki/Software_rot) Even if it were
open-sourced, the problem might be shifted to 'it's a Flash program' with all
the SWFs and JSFLs I can see within the executable folder.

If it wasn't clear by now, I'm not doing all of this just for myself - I want to
see animations like these beyond just from my own games, and no amount of effort
on my end will offset the constant decline of an aging editor. I also want
something that at least has a _chance_ at being carried forward when its no
longer maintained by its original devs . With all this being said, I would like
to introduce my solution:

<strong>SkelForm</strong> - A free and open-source 2D skeletal animator for
games.

## Skeletal Animation for Everyone

That's the tagline I'm building SkelForm (**Skel**etal **Form**ation) on - it's
a bit cringy, but it helps to keep in mind that SkelForm should ideally be
suited for both newcomers and veterans of animation software.

Let's get the easy points out of the way; it's free, not just as in
[free beer](https://www.gnu.org/philosophy/free-sw.html) but open-source. It's
on Windows, Mac, Linux, and... web! This is big not just because installation
isn't required, but it also provides a fallback if downloaded versions don't
support any particular platform (eg; FreeBSD, mobile, etc).

Let's briefly go over what SkelForm has (so far):

### A Friendly UI

As mentioned previously, DragonBones' UI is confusing. It attempts to copy
Spine's UI (which I'm also not a fan of) with an over-use of icons and no
singular source for where properties can be edited:

{{< figure src="/dragonbonesui.png" width=500px class="centered" caption="The bottom panel is used for 'basic' properties (green) while left is used for niche/advanced ones">}}

This layout has never made sense and I've never gotten used to it. What makes
far more sense is Godot/Unity's design, which puts every editable property in 1
place:

{{< html >}}

<div style="display: flex">
{{< figure src="https://blog.skelform.org/wp-content/uploads/2026/07/skf-1024x799.png" width=500px class="centered" >}}
{{< figure src="https://blog.skelform.org/wp-content/uploads/2026/07/godot-1024x746.png" width=500px class="centered" >}}</div>
<figcaption>SkelForm uses a similar UI structure as Godot/Unity; hierarchy (red) and properties (green) are split</figcaption>
{{< /html >}}

Certain properties like position, rotation, etc. can be edited by
other means, but their numerical values (which are the most important) are on
the right side like everything else. For a program whose only purpose is
animating, it shouldn't be any more complicated than that.

{{< figure
src="https://blog.skelform.org/wp-content/uploads/2026/07/Screenshot-2026-07-14-at-23.43.35-1024x771.png"
width=500px class="centered" caption="A worst-case instance of UI entropy for SkelForm" >}}

Managing the UI will only get harder as more features are added, but I
think it's fine in spite of all the features that SkelForm currently has to
offer. After all, it shouldn't be a lot.

### Lots of Features

A skeletal animator isn't complete until it has inverse kinematics and mesh
deformation. Even if most of your rigs use it, the potential of procedural
animation and faster workflows can't be overstated.

These features will have their own posts when the time comes, so have this
rapid-fire list for now:

- Inverse Kinematics w/ constraints (clockwise/counter-clockwise)
- Mesh deformation with binds, weights, and pathing
- Styles - mix-and-match texture system for skins/outfits
- Procedural physics via damping, swaying, bouncing

The above is just for runtime features - the editor alone can import and convert
PSD files into working armatures (provided that the
[right structure](https://skelform.org/user-docs/psd.html) is used), as well as
exporting to armature, spritesheets, and video.

As a developer it may seem daunting to see all of those runtime features and be
expected to implement them. Don't worry, the 'Everybody' in the earlier tagline
includes you.

### Skeletal Animation for Everyone\*

\*Including developers.

Besides the [User Documentation](https://skelform.org/user-docs) which contains
help for using the editor (as well as using complete runtimes), there's a
separate
[Developer Documentation](https://skelform.org/dev-docs/v0.7/introduction.html)
that is entirely dedicated to creating runtimes from scratch. While it's not
super detailed and still missing a lot of explanations, it contains commented
Typescript examples for every single implementation.

{{< figure
src="https://blog.skelform.org/wp-content/uploads/2026/07/image-3-1024x605.png"
width=500px class="centered" >}}

Although it's hard to market this as a selling point, being as friendly and
transparent about every part of the runtime specification and implementation is
core not just for others to integrate SkelForm, but also to hold it accountable
and ensure its complexity doesn't get out of control. If a feature is missing in
SkelForm, it's most likely because I haven't yet figured out a practical
implementation that's easily documentable.

To prove that all this documentation actually works, I've created not 1, not 2,
but 9 different runtimes (4 generic and 4 engine)!

{{< figure
src="https://blog.skelform.org/wp-content/uploads/2026/07/image-4-1024x401.png"
width=500px class="centered" caption="Runtimes for the big boys coming soon" >}}

You may be wondering why there isn't a Javascript game engine despite having a
Javascript runtime. That one was created for the
[web player,](https://github.com/Retropaint/skelform-web-player) which appears
just below the web editor on the site:

{{< html >}}

<script src="https://skelform.org/skelform-js.js"></script>
<script src="https://skelform.org/jszip.js"></script>
<script src="https://skelform.org/api.js"></script>
<script data-goatcounter="https://retropaint.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>

<script>
    async function start() {
        // Download and initialize .skf file and its armature.
        // Note: both functions below are async
        let rev_physics_frames = 5;
        let skellington = await SkfDownloadSample("https://skelform.org/editor/_skellington.skf");
        await SkfInit(skellington, glcanvas, rev_physics_frames);

        // more armatures can continue being loaded
        rev_physics_frames = 30;

        // Initialized armatures go into an 'skfCanvases' array.
        // All configurable settings are shown below, assuming the first canvas.
        // Everything else in each skfCanvas is automatically configured and should not be tampered with.
        skfCanvases[0].activeStyles = [skfCanvases[0].armature.styles[3]];
        skfCanvases[0].selectedAnim = 1;
        skfCanvases[0].smoothFrames = 0;
        skfCanvases[0].constructOptions.scale = { x: 0.1, y: 0.1 };
        skfCanvases[0].constructOptions.position = { x: 300, y: -200 };

        // Show web player. This is optional, and is only for showcases.
        // Parameters:
        // - Canvas container ID
        // - skfCanvas (use skfCanvases array)
        // - Show SkelForm branding? (default false)
        SkfShowPlayer("player", skfCanvases[0], false);

        // Start animating all armatures!
        // This must be called only once
        requestAnimationFrame(SkfNewFrame);
    }
    start();
</script>

<div style="width: 100%; display: flex; justify-content: center">
    <div id="player" style="width: 600px; height: 450px; font-family: arial; font-size: 14px; text-align: center">
        <canvas id="glcanvas" width="600" height="400" style="background: #685288"></canvas>
    </div>
</div>
<figcaption>This isn't an image! Click 'Play' and watch Skellington go :D</figcaption>

{{</ html >}}

It works just like any other runtime, and can be used to add SkelForm animations
to your own sites. :)

## Rant Over

That'll be all for my villain origin story. What started as an innocent attempt
to make a game with quirky animations led to a year-long (and counting) project
to bring it to the masses. Yes, it sounds ambitious and a bit delusional, but I
wouldn't have gone as far as I have if I didn't believe in it.

If you've read up to this point, thank you. I would appreciate if you gave
SkelForm and let me know what you think ([forums,](forum.skelform.org)
[itch,](https://retropaint.itch.io/skelform)
[reddit,](https://www.reddit.com/r/SkelForm/) etc). Video tutorials are
available in the [official YT channel](https://www.youtube.com/@SkelForm) if
you're ever lost.

Other aspects of SkelForm will be expanded in greater detail in future
blogposts. Until then, see you next time!

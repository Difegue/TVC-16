Title: Stylophone is now iPhone Duo™️and Liquid Glass®️ compatible   
Date: 2026-12-03 00:00  
Category: Software  
Tags: mpd, dotnet, c#, uwp, windows, ios, macos, catalyst, app store, music, client, stylophone, iphone duo, liquid glass
Slug: stylophone-28
Authors: Difegue  
HeroImage: images/stylophone/v28-stylohero.jpg  
Summary: i miss my surface duo tails  

It's time for a new [Stylophone](./stylophone-27.html) update!  
You can now control your [MPD server](https://www.musicpd.org/) with all the luxuries of _Liquid Glass_, and I'm only slightly late to the party...  

I did start the app's makeover as soon as that got announced in 2025, but then kinda got bored of it 😶    
With foldable iPhones requiring a UI revamp now, I had to lock in for a bit and get the app up to speed.  

In true ideaguy fashion, I'd done the logo last year before the rest 👍 Icon Composer is pretty fun!  
![New design new riff on the same icon that somehow looped back to the v1 design a bit this guy cant make up his FUCKING mind](/images/stylophone/v28-icon.png)  
Although you can pretty much entirely abandon the idea of playing with the squircle shape<sup id="ref-1">[*](#note-1)</sup> now.   

Stylophone doesn't really do anything crazy from a design standpoint that Liquid Glass would've broken beyond repair, but I cleaned up a bit of wonky UI by moving more actions to OS-sanctioned toolbar buttons.  
<sub>(Mostly so that the iPhone Duo's fucked up toolbar-on-the-side would work properly tbh)</sub>   

![Main playback view on iPhone Duo](/images/stylophone/v28-duo.jpg)  

I **did** have to add a bunch of manual breakpoints in code to get the UI to reflow itself properly in cases that the classic UIKit size class system doesn't accomodate.  

The [HIG](https://developer.apple.com/design/human-interface-guidelines/sidebars#macOS) nowadays implies you should resize your content when a sidebar is opened... but said content doesn't always change size classes even though it obviously becomes much smaller in width. Combine that with the Duo's 30 billion different postures and sizes and yeah, that sucked!  
All that work for a device that's too expensive for basically everyone...      

![Library view on iPad](/images/stylophone/v28-ipad.jpg)  
The one thing that's kinda fun about Liquid Glass is the [container view](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views#Combine-multiple-views-with-Liquid-Glass-containers) where if you put multiple glass surfaces together, they merge a bit.  
When I got to glassifying the playback bar with its little circular progress indicator, I got the idea to leverage that to make something that looks a bit like the Space Channel 5 logo thrown into a Windows Media Player skin.  
![Playback bar comparison between 2.7 and 2.8](/images/stylophone/v28-bars.jpg)  
Playback progress is now represented by the main bubble **filling up over time** as the song goes on. Initially, this was very little code at all for a pretty cool effect... You just draw a circle inside the glass button and the material handles all the warping and refraction effects.  

Except putting stuff inside the button makes it way too hard to see, so I moved it behind the button and ended up having to add a bunch of `CGTransform` bullshit to it just to follow the squash and stretch that happens when you drag Glass buttons around.  
I do like this stupid glass material all things considered... I think it was worth the extra time.   
<video controls repeat autoplay muted width="400px" src="images/stylophone/v28-liquid.mp4"></video>  
<sub>of course the one good video i have is of the full playback view where there's no bubble fill smh</sub>  

Stylophone is now also on the [Mac App Store](https://apps.apple.com/us/app/stylophone/id1644672889?platform=mac), and if you already bought the iOS version you should get that one for free.  
Last time I'd given away the Mac version separately as it was a bit odd-looking, but now that all the Apple OSes are glassed up, showing iPad UI on a computer is much less jarring than it used to be...    
![Stylophone on macOS Golden Gate](/images/stylophone/v28-catalyst2.png)  
With a bit more specific work to make it less jank on Mac, I think it's in a pretty good state to be shown alongside the iOS/iPad versions! Which means it's **sellable**! 🫰💰  

You do have to wonder whether it's really worthwhile to do Catalyst anymore when all Macs can just run iPad apps and there's barely any difference... It's still nice to get Desktop-sized menus<sup id="ref-2">[**](#note-2)</sup> at least.  
![Stylophone on macOS again, playback view](/images/stylophone/v28-catalyst.png)  
<sub>I don't really need to add this image here but I think the neon white OST cover looks really cool so there you go</sub>  
# 
### As usual, the apps can be downloaded from both the [Microsoft Store](https://www.microsoft.com/store/apps/9NCB693428T8?cid=storebadge&ocid=badge) and the [App Store.](https://apps.apple.com/us/app/stylophone/id1644672889?itsct=apps_box_link&itscg=30200)  

I hope you enjoy the updates! Free for existing users as always. Here's the full changelog:  

```
## All platforms
* Playlists and Album views now use sticky headers - No matter how far down you scroll, you can see the header by quickly scrolling up at any time!  
* A fresh new icon has been added thanks to messing around with Icon Composer.  
* Add functionality to open Album and Playlists in separate windows. (Windows/iPad/macOS only). 
* Lock reconnection attempts with Semaphores to mitigate socket exhaustion. 

## iOS
* Liquid Glass is here! Enjoy some 2026 Frutiger Aero-lookalike for your MPD client.  
  * This revamps multiple sections of the UI for a hopefully tighter experience overall.   
* Added support for iPhone Duo.  

## macOS
* The Catalyst version has gotten a bit more work and will be included with the iOS/iPad versions on the App Store moving forwards.  
* Fixed LibVLC bundling so that Local Playback works properly.     

## UWP 
* Added shortcut buttons to quickly scroll to the top/bottom of the Queue.  
* Added support for App Actions. This is basically an extension of the URL stuff from the last release, which you may or may not find useful. At some point Microsoft might expose them in the search box in Windows...  

See the full changelog here:
https://github.com/Difegue/Stylophone/compare/2.7.3...2.8.0
```

# Closing thoughts  

This is the release where I absolutely had to put down Visual Studio for Mac, but in the meantime [Rider](https://www.jetbrains.com/rider/) has largely caught up in terms of Xcode interop for native UI, so I just switched to that. It's been pretty seamless tbh!  

Liquid Glass itself however is pretty unfriendly to Interface Builder and my oldass storyboard-based workflow; They didn't update the Visual Effect View in the designer to expose the glass effects, so you need to either export the view via Outlets to the `ViewController`s and set the effect in code yourself... Or make a [wrapper class](https://github.com/Difegue/Stylophone/blob/dev/Sources/Stylophone.iOS/Helpers/GlassViews.cs) so you can tweak the parameters in IB directly.  

If I had to rewrite the entire UI out of IB I'd like to just do SwiftUI at this point, but the .NET [macios](https://github.com/dotnet/macios) bindings still don't support Swift in any fashion. <sub>(because it's a hard problem tbh!)</sub>  

Although since said bindings are basically maintained by one guy with Copilot now, it's possible they'll slop up their way to making that happen in the future? Maybe? This stuff has been in [prototype limbo](https://github.com/dotnet/runtimelab/tree/feature/swift-bindings) for a while, but since the ex-Xamarin parts of the .NET offering have been on life support it never got the manpower it needed.  

If you ignore literally everything wrong with the _generate endless amounts of code_ machine, then I can't deny that it **is** a good fit for a set of API bindings that need to stay updated every year to keep up with what Apple puts out. It's Microsoft and they probably won't run out of compute budget to keep that running! 🫠  
I do wish they just hired more folks working on this instead but again, they never did even before LLMs. 🤷  

As far as Stylophone itself goes, I'll keep it maintained as long as the current stack holds at the very least; I've added support for some of the newer commands in [MpcNET](https://github.com/Difegue/MpcNET) and that might translate into a few more features in a 2.9.0. (Recently Added page? An actual artist library view?)  

#

<sup id="note-1">[\*](#ref-1) It's a shame that icons on Apple platforms keep getting more and more homogenized, but at least there's built-in support for light/dark variants now! They'd never let me do shit like the [Sonic McOrigins icon](https://github.com/Difegue/LCDonald/blob/master/cover.png) now. </sup>  
<sup id="note-2">[\*\*](#ref-2) Although well, they're obviously going to make the context menus iPad-size in the future because of touchscreen Macs, right? Windows had to do the same and I can't imagine Apple being like "yeah 12px tall touch targets are perfectly fine send it"</sup>  

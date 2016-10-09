# Notes on making your first Xamarin App
These notes go with the [official Xamarin.Forms quick-start guide](https://developer.xamarin.com/guides/xamarin-forms/getting-started/hello-xamarin-forms/).
## Downloading and Installing
Download Xamarin Studio at [the Xamarin website](https://www.xamarin.com/download). It is free for most non-enterprise uses since Microsoft bought it. It is cross platform and should be available on any operating system you may use. You will need XCode installed. It's huge so... get started soon. You may need to free up some disk space to be able to do both.

When you have started the installation process, make sure to install everything besides the Mac SDK (unless you want to develop for Mac later on). You will need all of these to deploy cross-platform applications.

## Differences from the tutorial
You can follow the Xamarin.Forms Quickstart tutorial, but there are some minor changes you will need to be aware of:

- When you choose a template, it will be under Multiplatform, not cross-platform
- Uncheck the "Use XAML for user interface files" option. We will actually be using this option in the Chordial project, but it just makes 2 changes to scripts at the start. For the tutorials, you keep it unchecked so you can still follow along
- For Chordial, we kept the "use git for version control" and ".gitignore" options selected, but this unecessary if you are just trying it out to understand the process / have a scratch app to experiment with
- If you had an old version of XCode, like I did, and don't have 20gb free to update it after installing the massive Xamarin framework, right click the iOS project in the filetree on the left, go to Build > iOS build > Linker Behavior and set it to "Link Framework SDK's only" so that you can build it without error

## Explanation of the Quickstart App
### Xamarin
#### What is Xamarin?
It's complicated, so lets ask Wikipedia!
> Xamarin 2.0 was released in February 2013, along with Xamarin.Android and Xamarin.iOS that make it possible to do native Android, iOS and Windows development in C#, with either Visual Studio or Xamarin Studio. Developers re-use their existing C# code, and share significant code across device platforms. The product was used to make apps for several well-known companies including 3M, AT&T, HP, and Target. Xamarin integrates with Visual Studio, Microsoft's IDE for the .NET Framework, extending Visual Studio for Android and iOS development. Xamarin also released a component store to integrate backend systems, 3rd party libraries, cloud services and UI controls directly into mobile apps.

#### What is Xamarin Studio
> This document provides an overview of Xamarin Studio, the Integrated Development Environment (IDE) used to create iOS, Mac and Android applications, presenting the functionality that makes it an excellent tool for creating native mobile and desktop applications on the Xamarin platform.

#### What is Xamarin.Forms?
Xamarin.Forms is a subset of the Xamarin framework. It is the way you build cross platform apps with (more-or-less) one codebase, by designing the screens in a way that will compile to native iOS/Android targets with barely extra work. The XAML description language is a great, neat way to design a mobile app.

### Setup
The setup is the series of steps that you took to create the actual projectin Xamarin Studio. What follows is an explanation of what the various terms mean, and what the settings were for.

Xamarin is an incredibly robust and powerful, and with that inevitably comes several less desirable qualities in the form of arcane project settings/frameworks/terminology.

#### Code sharing option
Why did we select Use Portable Class Library, instead of Use Shared Project, as our shared code option?  

- Portable Class Library keeps almost all of the functionality and design in a single subproject, and when you compile it to different targets, Xamarin converts it to whatever the native platform of that target is. When you need to do device-specific things, you declare an interface and write seperate implementations of that interface for iOS and Android. This is a very neat way to do things, but it lacks full access to the .NET framework
- Shared Projects have full access to the .NET framework, but they have numerous downsides such as having to use comiler directives and generally having problems with structure

#### "Use XAML for user interface" option
Previously, the layouts of Xamarin applications was written in C#, in the same files that held the functionality of the app. In addition to totally ruining the MVC architecture, it was also a really obnoxious way to create layouts, which are usually written with a markup language like in HTML, or XML in Android Studio. This option just makes it so that it initializes the starting files to use the XAML format. When I created the Chordial app, I selected this, because we will be using XAML. The tutorial actually also uses XAML, but it was written before the option to initialize the first file as XAML was implemented, so they just don't bother to change it.


### To Do: Explain the rest
However, there are also explanations given in the next part of the tutorial, Part 2: deep dive.
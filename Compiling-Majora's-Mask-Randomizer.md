2020-05-08 

Majora Mask Randomizer is a C#/.NET application that compiles to Windows, well it compiles to Linux too but the UI is broken and cannot be used that way right now. The plan is to make a web UI in the future, but that's a long ways off.

Compiling MMR isn't that complicated, some projects fails to give you any info and use convoluted build scripts or require so many dependencies its a pain to setup, but MMR isn't too bad.

1) Download the project
2) Install prerequisites
3) Compile the project

# Download the project
The whole project is on Github, A website that allows multiple developers to host, share, and work on code together. The project can be downloaded to your local machine to work on with by either cloning a copy of the repo for yourself, or if you just want to build without making changes, you can just pull the online version to your own machine.

Starting on this page: https://github.com/ZoeyZolotova/mm-rando/

To Create your own fork, in the top right corner is the fork button.

To Download either your fork or Zoey's main version, use the green button on the top right of the webpage to get the link to clone the git repository.

If you download the code as a zip, extract the zip to wherever you want to work on it.

If you want git to work with this repo, you need to install git for windows and then clone the repository with the link provided.

# Install Prerequisites
MMR has two software frameworks:  
.NET Framework Dev Pack (SDK)   
https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-developer-pack-offline-installer  
.NET CORE SDK  
https://dotnet.microsoft.com/download/dotnet-core/thank-you/sdk-3.1.201-windows-x64-installer  

You want the versions that work with your specific computer that you wish to compile with.

And you want a compiler that can compile C#/.NET programs. Microsoft wants you to buy the expensive Visual Studio, the free version called "VS community edition" works fine if you cannot afford the more expensive 

Do not use VSCode or VSCodium for this project, it takes 10x as much effort and if you can figure that out this whole guide is pointless for you. 

It might be possible to compile this project in another IDE that supports C# and .NET, like eclipse, but I haven't tried.

# Compile the project
Navigate to your the location on your computer where you placed/cloned the project.

With Visual Studio, you should be able to just open the sln file, select the target MMR.UI and hit the green arrow at the top of the program to compile, if any additional requirements are needed VS automatically downloads them for you.

Troubleshooting:

If you have questions or issues, please post in the discord: https://discord.gg/8qbreUM in the #dev-talk channel

If you don't get a response, ping Zoey directly after at least 48 hours (She's active but also busy, she might have seen your question but was too busy to respond and forgot to get back to you)
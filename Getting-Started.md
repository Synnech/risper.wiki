# What is Risper
Risper is a beta, currently work in progress, effective remote administration tool, currently available as a pre-release.
<br><br>

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **Please note that Synnech does not condone the use of Risper for malicious purposes.**

# Requirements
The following prerequisites are required for Risper to function properly:
* [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/download/dotnet-framework/net48)
* [Microsoft Visual C++ 2015-2019 Redistributable 64 Bit](https://aka.ms/vs/16/release/vc_redist.x64.exe)

# Installation
1. Download [**Risper.Installer.exe**](https://github.com/Synnech/risper/releases).
2. Run **Risper.Installer.exe**.
3. Agree to the End-User License Agreement (EULA).
4. Select the installation directory.
5. Select the additional tasks if desired.
6. Proceed with the installation process.
<br><br>

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **Please ensure that you're using the latest currently available version of Risper, as we do not provide support for older, legacy versions. Furthermore, they may be outdated and negatively affect your experience.**

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **The aforementioned installation process applies both for the client and the server.**

# Usage
### Configuring Risper
1. Determine the IPv4 IP address of the server.
2. Enter the IP into the _**.ip**_ file, **both on the server and the client**.

### Starting Risper
1. Launch the server interface by running the **Risper.Server.exe**.
2. Start the server by selecting **Start Server**.
3. Launch the client services on the client machine, by running the **Server.Client.exe**.

### Utilizing Risper
Risper incorporates a wide variety of features, available at your convenience, such as:
* **Server status**: Displays the current status of the server.
* **Desktop viewer**: Allows you to examine the desktop of the client by taking a screenshot.
* **Voice**: Uses the built-in Microsoft voice synthesizer to generate and play audio on the client machine.
* **Message box**: Displays a customized dialog box on the client machine.
* **Keylogging**: Records (logs) the keys struck on the client keyboard. The data, sent and stored on the server, can be retrieved by the user afterwards.
* **Typing**: Acting as a text entry interface, allows you to enter text information directly on the client machine.
* **System commands**: Establishes direct connection with the client's command-line interface, providing you with the ability to execute commands at your convenience. 


> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **In order to automatically obtain access to the client whenever the machine is booted, feel free to utilize the startup folder.**

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **Please note that, although we're currently providing support exclusively for connections established on the LAN network, external connections are theoretically possible to achieve by using port forwarding.**

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **The client application has been designed to function in the background exclusively and may occasionally require additional permissions in order to connect. Furthermore, it will only attempt to connect to the desired server for a couple of seconds until ceasing.**

> ![information dot](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Info_icon-72a7cf.svg/14px-Info_icon-72a7cf.svg.png) **Please ensure that you're launching the server prior to the client, as they will not be able to establish connection otherwise.**

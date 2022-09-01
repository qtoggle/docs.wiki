
 * [General](#general)
     * [What is qToggle?](#what-is-qtoggle)
     * [Where does the name come from?](#where-does-the-name-come-from)
     * [What can I do with qToggle?](#what-can-i-do-with-qtoggle)
     * [What hardware do I need to use qToggle?](#what-hardware-do-i-need-to-use-qtoggle)
     * [How is qToggle different from other similar solutions?](#how-is-qtoggle-different-from-other-similar-solutions)
     * [Does qToggle require Internet access?](#does-qtoggle-require-internet-access)
     * [Can I access my qToggle devices from the Internet?](#can-i-access-my-qtoggle-devices-from-the-internet)
     * [Is my data safe? Is it transmitted to a cloud server?](#is-my-data-safe-is-it-transmitted-to-a-cloud-server)
     * [Is there a qToggle smartphone app?](#is-there-a-qtoggle-smartphone-app)
     * [There seem to be many qToggle subprojects/components; what is their role? Do I need to install all of them?](#there-seem-to-be-many-qtoggle-subprojectscomponents-what-is-their-role-do-i-need-to-install-all-of-them)
     * [I want to try out qToggle; what's the easiest way to do that?](#i-want-to-try-out-qtoggle-whats-the-easiest-way-to-do-that)
 * [Support & Documentation](#support--documentation)
     * [Where can I find documentation on qToggle?](#where-can-i-find-documentation-on-qtoggle)
     * [Is there a forum?](#is-there-a-forum)
     * [Is there a support/community channel?](#is-there-a-supportcommunity-channel)
     * [Do you have a Facebook page?](#do-you-have-a-facebook-page)
     * [I think I found a bug; where do I report it?](#i-think-i-found-a-bug-where-do-i-report-it)
     * [I'd like to propose a new feature or an improvement to an existing one; how do I do that?](#id-like-to-propose-a-new-feature-or-an-improvement-to-an-existing-one-how-do-i-do-that)
 * [Devices & Firmware](#devices--firmware)
     * [Is there a list of supported devices?](#is-there-a-list-of-supported-devices)
     * [What is a port?](#what-is-a-port)
     * [Could qToggle break my device? Will I lose the warranty?](#could-qtoggle-break-my-device-will-i-lose-warranty)
     * [How do I add a new device to my system?](#how-do-i-add-a-new-device-to-my-system)
     * [How do I add a device whose password I don't know?](#how-do-i-add-a-device-whose-password-i-dont-know)
 * [The Hub](#the-hub)
     * [What is a hub?](#what-is-a-hub)
     * [How can I install my hub?](#how-can-i-install-my-hub)
     * [What is the default username/password?](#what-is-the-default-usernamepassword)
     * [Can I backup my data?](#can-i-backup-my-data)
     * [Can I use a qToggle device without a hub?](#can-i-use-a-qtoggle-device-without-a-hub)
 * [The App](#the-app)
     * [The app is not listed on Google Play or App Store; how do I install it?](#the-app-is-not-listed-on-google-play-or-app-store-how-do-i-install-it)
     * [How do I update the app?](#how-do-i-update-the-app)
     * [Can I use the app on my laptop as well as on my smartphone?](#can-i-use-the-app-on-my-laptop-as-well-as-on-my-smartphone)
 * [Licensing](#licensing)
     * [What license is qToggle released under?](#what-license-is-qtoggle-released-under)
     * [Can I use qToggle for private purposes?](#can-i-use-qtoggle-for-private-purposes)
     * [Can I use qToggle for commercial purposes?](#can-i-use-qtoggle-for-commercial-purposes)
     * [Can I modify the source code?](#can-i-modify-the-source-code)
 * [Development](#development)
     * [What languages & technologies does qToggle use?](#what-languages--technologies-does-qtoggle-use)
     * [Why did you choose HTTP over MQTT?](#why-did-you-choose-http-over-mqtt)

---


## General

### What is qToggle?

qToggle proposes a standard way of interconnecting devices. It is built around a flexible, yet powerful [API](https://github.com/qtoggle/docs/wiki/API-Specifications), allowing various types of devices to work together.

### Where does the name come from?

Nothing in particular.

### What can I do with qToggle?

Here's a non-exhaustive list of possible use cases:
 * home automation
 * small industrial automation
 * building management system
 * remote control of actuators
 * remote reading of sensors
 * Internet of Things
 * smart control of hobby projects

### What hardware do I need to use qToggle?

It is recommended that you use a [Raspberry Pi](https://www.raspberrypi.org/) board, but you can run the software on virtually any decent computer you may have at your disposal.

Then you'll probably need some devices to control. Here's a list of [supported devices](https://github.com/qtoggle/espqtoggle/wiki/Supported-Devices). Keep in mind that you can also use a Raspberry Pi board equipped with [peripherals](https://github.com/qtoggle/qtoggleos/wiki/Common-Peripherals).

A regular Ethernet and/or Wi-Fi local network is usually enough for a working qToggle setup.

### How is qToggle different from other similar solutions?

While other similar solutions try to accommodate a very large range of devices, along with various many technologies, qToggle works with a selected list of devices, imposing a unitary API, firmware and so on. There is, of course, an obvious disadvantage to this approach: many of your favorite devices probably aren't supported. However, here are the reasons why we decided to go this way:
 * We provide the _opensource_ firmware; this means that no hacks and no 3rd party hubs or clouds are required.
 * All devices speak the same language (API) and are controlled the same way.
 * The supported devices are tested thoroughly, with a well documented installation procedure.
 
This doesn't mean that other devices can't be added to qToggle: there are [add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons) that provide bridges and adaptation layers to different peripherals, networks and technologies.

### Does qToggle require Internet access?

No. There's no _requirement_ for Internet access, but it is highly recommended, as firmware updates and system time synchronization are normally done via Internet.

### Can I access my qToggle devices from the Internet?

The answer is technically, yes. However you'll need to ensure that:
 * you have a public (routable) IP address,
 * you have configured your router to forward required port(s) to your qToggle hub,
 * you have set up a dynamic DNS service (see [Dynamic DNS](https://github.com/qtoggle/qtoggleos/wiki/Dynamic-DNS) if running qToggleOS), and
 * you have set up HTTPS (see [Dynamic DNS](https://github.com/qtoggle/qtoggleos/wiki/HTTPS) if running qToggleOS)

### Is my data safe? Is it transmitted to a cloud server?

Your qToggle data is definitely safe, as it never leaves your local network. And no, there's no cloud involved.

However, you must ensure your network meets the required security standards, by keeping your router/access point's firmware up to date and by ensuring your devices have complex-enough passwords.

### Is there a qToggle smartphone app?

Yes and no. Yes, there's a [progressive web app](https://en.wikipedia.org/wiki/Progressive_web_application) that works on virtually all existing smartphones and tables, but you won't find it on Google Play or App Store, since it's practically a _web_ application. It feels like a real app, so you don't have to worry about that.

### There seem to be many qToggle subprojects/components; what is their role? Do I need to install all of them?

Things may look complicated but in fact they aren't. The qToggle ecosystem is composed of:
 * [qToggleServer](https://github.com/qtoggle/qtoggleserver) - the main component that acts as a hub and that also provides the friendly web app
 * [qToggleOS](https://github.com/qtoggle/qtoggleos) - an OS ready to be used with Raspberry Pi boards and which basically runs qToggleServer
 * [espQToggle](https://github.com/qtoggle/espqtoggle) - the firmware that powers the ESP-based devices
 * [add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons) - optional pieces of software that enhance the functionality of qToggleServer
 * other tools and packages that are specific to certain setups and use cases

You'll have to choose between qToggleServer and qToggleOS, depending on whether you want to run it on a Raspberry Pi or not. Then, if you're dealing with ESP devices, you'll have to flash them with corresponding firmware, as their installation pages indicate. The rest is optional.

### I want to try out qToggle; what's the easiest way to do that?

If you own a spare Raspberry Pi, just download [qToggleOS](https://github.com/qtoggle/qtoggleos/wiki) and install it on an SD card.

Otherwise, you could run qToggleServer in [Docker](https://github.com/qtoggle/qtoggleserver/wiki/Install-In-Docker), on your laptop.
 

## Support & Documentation

### Where can I find documentation on qToggle?

Well, since you're reading this, you've probably already found the [qToggle Docs wiki](https://github.com/qtoggle/docs/wiki). This repository provides common documentation that is not specific to any device or component.

For each qToggle component there's a wiki that offers specific documentation. Feel free to browse them:
 * [qToggleServer wiki](https://github.com/qtoggle/qtoggleserver/wiki)
 * [qToggleOS wiki](https://github.com/qtoggle/qtoggleos/wiki)
 * [espQToggle wiki](https://github.com/qtoggle/espqtoggle/wiki)

### Is there a forum?

You can start or join a discussion on our [Facebook Group](https://www.facebook.com/groups/qToggle/).

Or, if you'd rather not use Facebook, there's a [Google Group for qToggle users](https://groups.google.com/forum/#!forum/qtoggle).

### Is there a support/community channel?

Yes, sure: join us on [Gitter](https://gitter.im/qtoggle/community).

Also make sure to join our [Facebook Group](https://www.facebook.com/groups/qToggle/).

### Do you have a Facebook page?

Sure: https://www.facebook.com/qtoggle.

### I think I found a bug; where do I report it?

If you think you found a bug, please try to determine to which project it belongs and open an issue:

 * [qToggleServer issues](https://github.com/qtoggle/qtoggleserver/issues)
 * [qToggleOS issues](https://github.com/qtoggle/qtoggleos/issues)
 * [espQToggle issues](https://github.com/qtoggle/espqtoggle/issues)

If you're unsure where the issue should be posted, just use qToggleServer's issue tracker and we'll do the triage ourselves.

However, before opening the issue, please do a quick search for similar issues, just to make sure the issue hasn't already been reported by someone else.

When you fill out the issue form, please use the template; it offers context that helps us better understand and possibly reproduce your bug.

### I'd like to propose a new feature or an improvement to an existing one; how do I do that?

First, please try to determine to which project it belongs and open an issue:

 * [qToggleServer issues](https://github.com/qtoggle/qtoggleserver/issues)
 * [qToggleOS issues](https://github.com/qtoggle/qtoggleos/issues)
 * [espQToggle issues](https://github.com/qtoggle/espqtoggle/issues)

If you're unsure where the issue should be posted, just use qToggleServer's issue tracker and we'll do the triage ourselves.

However, before opening the issue, please do a quick search for similar issues, just to make sure the issue hasn't already been proposed by someone else.

When you fill out the issue form, please use the template; it offers context that helps us better understand your proposal.


## Devices & Firmware

### Is there a list of supported devices?

If you're looking for devices from the Raspberry Pi family, all of them are supported. See [this](https://github.com/qtoggle/qtoggleos/wiki/Installation#download-os-image) page for a list of models and generations.

As for the ESP8266/ESP8285-based devices, [here](https://github.com/qtoggle/espqtoggle/wiki/Supported-Devices) is a comprehensive list of supported devices.

### What is a port?

In qToggle terminology, a port is anything that can be set a value or get a value from. It can be a hardware port, such as a GPIO or an ADC, or it can be something as abstract as the armed state of an alarm. Ports are the elementary pieces of the qToggle automation.

From a programming point of view, you can think of ports as variables of boolean or numeric types: you read values from and write values to them. Some of them are read-only. Some of them have a side effect when receiving certain values.

### Could qToggle break my device? Will I lose the warranty?

Normally, the qToggle firmware cannot harm your device (at least not physically). However you may lose some of the original device's functions that may not be supported by the qToggle-provided firmware. If you're concerned about that, you should backup the original firmware and keep it in case you'll change your mind and need to restore it.

The warranty will most likely be lost if you attempt to return it a different firmware than the original one.

### How do I add a new device to my system?

Open the [web app](https://github.com/qtoggle/qtoggleserver/wiki/Web-App) and access the _Devices_ section. In the add device form, you have the following options:
 * use the *discover* button to discover devices that are around your hub
 * enter the URL of your device (simply use its IP address after `http://`), if the device is already on your network

If you can't find the _Devices_ section, make sure the [`slaves.enabled`](https://github.com/qtoggle/qtoggleserver/wiki/qtoggleserver.conf#slavesenabled) option is `true` in your configuration file.

### How do I add a device whose password I don't know?

You'll need to put your device into setup mode. Devices are normally equipped with a setup button. It's either a dedicated (often hidden) button or is one of the buttons that are used during normal device functioning. Just press and hold this button for at least 5 seconds, until the Wi-Fi LED (if present) will start blinking fast. Your device is now in setup mode.

A device in setup mode will require no password to be operated. At this point, you have the following options:
 * adopt it in your hub (see [How do I add a new device to my system?](#how-do-i-add-a-new-device-to-my-system))
 * configure the device via its web interface, accessed using its temporary access point, with e.g. a mobile phone


## The Hub

### What is a hub?

A hub, in qToggle terminology, is a special master device that controls other slave devices. Any device that runs [qToggleServer](https://github.com/qtoggle/qtoggleserver) can play the role of a hub. In complex setups, a hub can itself be a slave device for another higher hub.

Hubs usually provide a user interface in the form of a web app which allows management of the hub itself and its controlled slave devices.

### How can I install my hub?

Setting up a hub is as simple as starting as installing & running [qToggleServer](https://github.com/qtoggle/qtoggleserver) in one of the available methods. See [Getting Started](https://github.com/qtoggle/qtoggleserver/wiki/Getting-Started#installation) for details.

### What is the default username/password?

Use `admin` with empty password. Please make sure though to set a strong password for your device(s) as soon as you log in.

### Can I backup my data?

Yes, you can backup and restore the configuration of any of your devices using the Backup and Restore buttons on the device's setting page, in the web app. For more technical details regarding the backup/restore procedure and format, see [Backup & Restore](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.1#backup--restore).

### Can I use a qToggle device without a hub?

Yes, you can use a qToggle device without a hub. If, however, you're thinking of using an ESP-based device without a hub, keep in mind that you won't get a user interface to configure and control it.


## The App

### The app is not listed on Google Play or App Store; how do I install it?

The app is a [progressive web app](https://en.wikipedia.org/wiki/Progressive_web_application) that works on virtually all existing smartphones and tables, but you won't find it on Google Play or App Store, since it's practically a _web_ application. It feels like a real app, so you don't have to worry about that.

It comes by default with (any flavor) of [qToggleServer](https://github.com/qtoggle/qtoggleserver) and will prompt to be installed on your smartphone as soon as you visit the web frontend of the server using your browser. Once installed (also known as _being added to home screen_ in the context of a PWA), you can find it along with the rest of the apps and access it as a regular app.

### How do I update the app?

Being bundled with [qToggleServer](https://github.com/qtoggle/qtoggleserver), you'll receive updates for the web app whenever you update your qToggleServer installation. Just make sure to use _pull-to-refresh_ inside the app and you should be running the latest version.

### Can I use the app on my laptop as well as on my smartphone?

Yes, the app is a responsive web application that adapts to the layout of the device that it runs on. Therefore it works and looks well on practically any kind of device with any screen size.


## Licensing

### What license is qToggle released under?

There are multiple licenses that need to be taken into account, as the qToggle ecosystem is made of multiple components and each component relies on many other libraries and programs authored by the opensource community, each one distributed under a specific license.

Nevertheless, the source code that has been written by the qToggle team for the community is released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

### Can I use qToggle for private purposes?

Most certainly. This is one of the reasons why we released the software to the community. However, keep in mind that you are doing so at your own risk and the qToggle team assumes no responsibility for any damage that occurs as a result of using qToggle.

### Can I use qToggle for commercial purposes?

Yes, you can, but under the [terms of the Apache license](http://www.apache.org/licenses/LICENSE-2.0#redistribution).

### Can I modify the source code?

Of course you can. And you are not required to publish them. If however you think other users could benefit from your work, contributing back to the community would be appreciated.

See also http://www.apache.org/foundation/license-faq.html#Must-Contribute and http://www.apache.org/foundation/license-faq.html#Distribute-changes for more details.


## Development

### What languages & technologies does qToggle use?

[qToggleServer](https://github.com/qtoggle/qtoggleserver) has a backend and a frontend. The backend is written in **Python** and makes intensive use of the **asyncio** facility that comes with Python. The frontend is written in Javascript using an **ECMAScript 2018** compatible syntax. The app comes as a [progressive web app](https://en.wikipedia.org/wiki/Progressive_web_application).

[espQToggle](https://github.com/qtoggle/espqtoggle) is written in **plain C** and is based on Espressif's [ESP8266 non-OS SDK](https://github.com/espressif/ESP8266_NONOS_SDK).

[qToggleOS](https://github.com/qtoggle/qtoggleos) is a Linux lightweight OS based on [thingOS](https://github.com/ccrisan/thingos), which in turn is based on [BuildRoot](https://buildroot.org/).

[qToggle API](https://github.com/qtoggle/docs/wiki/API-Specifications) follows the [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) recommendations. It uses **JSON** as message format and various standard HTTP headers to transmit requests and responses.

### Why did you choose HTTP over MQTT?

While MQTT seems to be the _de facto_ standard these days for the *IoT* & friends, here are the reasons why we thought HTTP would be a better choice for qToggle:

1. HTTP is more accessible than MQTT. You can easily check out if a device works or what it has to say, using a web browser or a command line tool such as `curl`. HTTP is by nature a **text** protocol with usually a textual payload, which makes it more human readable and debuggable.
2. HTTP passes through proxies and virtually any kind of local network there is today. It's also probably the most used protocol ever. You can't say that about MQTT.
3. While both HTTP and MQTT are transport protocols, HTTP comes with some goodies that can be used out-of-the-box, such as URLs, methods, status codes and headers. Aside from topics, you don't get much of that from MQTT.
4. MQTT's topology requires a central server which becomes a **single point of failure** and represents yet another service that needs to be installed and maintained. In the topology proposed by qToggle, hubs can go offline without affecting more than the branch of the hierarchy tree that they control.
5. Admitting it's pretty cool for every device to be able to **directly talk to any other device** in the network, this isn't really a requirement for qToggle nor for automation systems, in general.
6. MQTT usually offers a **high scalability factor** when it comes to the number of devices connected to the MQTT network. At the same time, the qToggle hierarchical model offers the possibility of connecting thousands of devices in a single setup, before probably saturating the network.
7. MQTT is often deemed **lightweight**, when compared to HTTP. This is definitely true, but remember that on top of MQTT you'll have to use a protocol that offers what HTTP already offers (e.g. methods, headers and statuses). If you really need lightweight communication, there's [CoAP](https://en.wikipedia.org/wiki/Constrained_Application_Protocol) and on top of it you can transmit [CBOR](https://en.wikipedia.org/wiki/CBOR) messages. And these two are closer to the HTTP world than to MQTT.

Overall, we're not saying MQTT is bad, it's just that it gives a false impression of solving all problems that people encounter in the IoT world. It does provide solutions for some of them, but it's definitely not what people expect from it.

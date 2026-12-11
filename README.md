[![Published on Vaadin Directory](https://img.shields.io/badge/Vaadin%20Directory-published-00b4f0.svg)](https://vaadin.com/directory/component/share-easy-add-on)
[![Stars on vaadin.com/directory](https://img.shields.io/vaadin-directory/star/share-easy-add-on.svg)](https://vaadin.com/directory/component/share-easy-add-on)
[![Build Status](https://github.com/FlowingCode/ShareEasy/actions/workflows/snapshot.yml/badge.svg)](https://github.com/FlowingCode/ShareEasy/actions/workflows/snapshot.yml)
[![Vaadin Directory](https://img.shields.io/vaadin-directory/v/share-easy-add-on)](https://vaadin.com/directory/component/share-easy-add-on)
[![Javadoc](https://img.shields.io/badge/javadoc-00b4f0)](https://javadoc.flowingcode.com/artifact/org.vaadin.addons.flowingcode/share-easy-addon)

# Share Easy Add-on

Share Easy provides easy social media sharing capabilities by displaying a social media menu that can have different modes and customizations.

This component is a wrapper of [Sharee](https://github.com/parsagholipour/sharee) package.

## Features

- Default social media drivers to share links easily: Copy, Twitter, Facebook, Linkedin, Whatsapp, Telegram.
- Modes to display the Easy Share menu: Fixed, Normal, Hover, Text, Dropdown.
- By defaut, locale and keys are in English but custom locales and keys can be defined.
- Listen to share actions to track which driver was clicked.

## Supported versions

Supported versions: Vaadin 24-25 (add-on version 2.x)

## Online demo

[Online demo here](http://addonsv24.flowingcode.com/share-easy)

## Download release

[Available in Vaadin Directory](https://vaadin.com/directory/component/share-easy-add-on)

### Maven install

Add the following dependencies in your pom.xml file:

```xml
<dependency>
   <groupId>org.vaadin.addons.flowingcode</groupId>
   <artifactId>share-easy-addon</artifactId>
   <version>X.Y.Z</version>
</dependency>
```
<!-- the above dependency should be updated with latest released version information -->

```xml
<repository>
   <id>vaadin-addons</id>
   <url>https://maven.vaadin.com/vaadin-addons</url>
</repository>
```

SNAPSHOT versions are published to [GitHub Packages](https://github.com/FlowingCode/ShareEasy/packages) (`https://maven.pkg.github.com/FlowingCode/ShareEasy`), which requires authenticating with a GitHub token that has the `read:packages` scope.

## Building and running demo

- git clone repository
- mvn clean install jetty:run

To see the demo, navigate to http://localhost:8080/

## Release notes

See [here](https://github.com/FlowingCode/ShareEasy/releases)

## Issue tracking

The issues for this add-on are tracked on its github.com page. All bug reports and feature requests are appreciated. 

## Contributions

Contributions are welcome. There are two primary ways you can contribute: by reporting issues or by submitting code changes through pull requests. To ensure a smooth and effective process for everyone, please follow the guidelines below for the type of contribution you are making.

#### 1. Reporting Bugs and Requesting Features

Creating an issue is a highly valuable contribution. If you've found a bug or have an idea for a new feature, this is the place to start.

* Before creating an issue, please check the existing issues to see if your topic is already being discussed.
* If not, create a new issue, choosing the right option: "Bug Report" or "Feature Request". Try to keep the scope minimal but as detailed as possible.

> **A Note on Bug Reports**
> 
> Please complete all the requested fields to the best of your ability. Each piece of information, like the environment versions and a clear description, helps us understand the context of the issue.
> 
> While all details are important, the **[minimal, reproducible example](https://stackoverflow.com/help/minimal-reproducible-example)** is the most critical part of your report. It's essential because it removes ambiguity and allows our team to observe the problem firsthand, exactly as you are experiencing it.

#### 2. Contributing Code via Pull Requests

As a first step, please refer to our [Development Conventions](https://github.com/FlowingCode/DevelopmentConventions) page to find information about Conventional Commits & Code Style requirements.

Then, follow these steps for creating a contribution:
 
- Fork this project.
- Create an issue to this project about the contribution (bug or feature) if there is no such issue about it already. Try to keep the scope minimal.
- Develop and test the fix or functionality carefully. Only include minimum amount of code needed to fix the issue.
- For commit message, use [Conventional Commits](https://github.com/FlowingCode/DevelopmentConventions/blob/main/conventional-commits.md) to describe your change.
- Send a pull request for the original project.
- Comment on the original issue that you have implemented a fix for it.

## License & Author

This add-on is distributed under Apache License 2.0. For license terms, see LICENSE.txt.

Share Easy Add-on is written by Flowing Code S.A.

# Developer Guide

## Getting started

```java
/* Fixed mode */
FixedShareEasy.create().forComponent(this);

/* Normal mode */
Div div = new Div();
NormalShareEasy.create().withNoTitle(true).forComponent(div);
add(div);
```

## Listening to share actions

Register a listener to be notified when one of the share drivers is clicked. The event exposes the
clicked driver (both as the raw name and, for default drivers, as a `Driver` enum value) and the
share link:

```java
Div div = new Div();
NormalShareEasy.create()
    .withShareListener(event -> Notification.show("Shared via " + event.getDriverName()))
    .forComponent(div);
add(div);
```

## Special configuration when using Spring

By default, Vaadin Flow only includes `com/vaadin/flow/component` to be always scanned for UI components and views. For this reason, the add-on might need to be allowed in order to display correctly. 

To do so, just add `com.flowingcode` to the `vaadin.allowed-packages` property in `src/main/resources/application.properties`, like:

```
vaadin.allowed-packages = com.vaadin,org.vaadin,dev.hilla,com.flowingcode
```
 
More information on Spring scanning configuration [here](https://vaadin.com/docs/latest/integrations/spring/configuration/#configure-the-scanning-of-packages).

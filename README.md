![App Brewery Banner](Documentation/AppBreweryBanner.png)

# Magic 8 Ball

## Our Goal

The objective of this challenge is to apply the skills you learned in the Dicee tutorial and get you making an app with functionality all by yourself. There’s no new concepts here. But you’re flyin’ solo this time! Most of the programming skills are gained in the challenges rather than the tutorials. It’s when you’re using your new-found programming skills to bend the app to your will that you’re truly levelling up as a developer.

## What you will create

The app changes the Magic 8 Ball image to one of five bundled responses when the user taps the button.

## Project Overview

Magic 8 Ball is a small UIKit learning app that demonstrates a button action updating an image in an iOS app.
It is a companion challenge for The App Brewery's Complete App Development Bootcamp.

## Features and Flow

The storyboard connects the button to `onClickButton`. The view controller selects a random image from a
five-image array and assigns it to the ball image view.

## Technology Stack

- Swift 5 and UIKit.
- Xcode project targeting iOS 13.0 or later.
- No external packages, database, or network service are configured.

## Repository Structure

- `Magic 8 Ball/`: app delegate, scene delegate, view controller, storyboard, and assets.
- `Magic 8 Ball.xcodeproj/`: Xcode project and build settings.
- `Documentation/`: course/readme images.

## Setup and Run

Open `Magic 8 Ball.xcodeproj` in Xcode, select an iOS simulator or device, and run the app. No automated test
target is included.

## Architecture and Integrations

`ViewController` contains the response image array and button action. All response images are bundled in the
asset catalog; no network or device permissions are used.

## Roadmap and Known Limitations

- The app returns a random bundled image; no text input or persistent answer history is implemented.
- No TODO/FIXME markers or tests were found.

## Verification Required

The project declares iOS 13.0 and Swift 5.0; a compatible Xcode version is not pinned.

>This is a companion project to The App Brewery's Complete App Development Bootcamp, check out the full course at [www.appbrewery.co](https://www.appbrewery.co/)

![End Banner](Documentation/readme-end-banner.png)


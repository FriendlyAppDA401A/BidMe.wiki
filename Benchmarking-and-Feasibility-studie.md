## Feasibility study
### Introduction

First of all, after discussing and agreeing on the app concept, we started to design the app and wrote down the basics features needed and thought about making it as simple as possible for everyone using our application. 
As a result, we went through the Firebase documentation for Android and saw what can be implemented by experimenting the examples available out there. 

### Strengths

Since many bidding apps are already available, there would not be a big challenge to reproduce the logic and apply in our concept. We come from different programming background, either java programming or web programming but we all know the basics Android programming for this purpose. 
We decided on trying to merge Bidhub app Android, a GitHub open source project repository, with AuctionApp as a bulk of our Android application. 
 
### Potential weakness 

Our main potential problem would be to handle the bid conflicts when two people bid in the same time but one of them bid more and the other person think he would bid on the orignal price but because of the latency between the client and the server could actually make him to bid on the new price. Thus, we will have to figure out how we could manage to implement the latency that keeps everything under control. Another potential problem would be that a bidder losses the internet connection on their phone and will not be able to add more bids. We don't take responsibility for the users private phone. So the winning bid on the main screen is the winner, **that's it**.

### Technical Resources 

* Android

Our apps will be developed with Android based on Java. Furthermore, we aim to restrict the bidding area in order to preventing people to bid if they are not present in the room. We could get inspired on our previous Treasure Hunt assignment that we did during the Android course to reproduce this feature.  
  
* Java Swing 

Regardless to the main screen, we thought that could be more interesting to develop the interface with Java thanks to the library Swing because we will be able to apply our knowledge learned in the course. Our idea is to display the bid activity on the main screen with an image, a title, a description, a timer and a bid historical so that the users can be focused on their phone with different buttons with the bid values. 

* Webpage 

We are also thinking about developing a webpage in parallel because that would make easier to deploy our AuctionApp on different public screen without any setting it up. After reading up the Firebase documentation, that could be implemented with the javascript to display the data in the dynamic way. 
 
## Benchmarking

Afterwards, we did a bit of benchmarking and we researched others equivalent android applications on Google play store and internet to get an idea on how a basic auction app looks like. Thereby we found many apps based on bidding but only through the app which is not our aim. 
Here we want to connect people in a physically place directly after the bidding.  
Nevertheless, we found some patterns which matched with our concept even if the whole bidding activity happens through the phone. 

**** Android : 
* Live Auctions
* Ebay
* Tophatter: Fashion Shopping
* GunBroker
* BidHub
* TradeMe

## Sources

https://github.com/HubSpot/BidHub-Android an open source project which show us how can we handle the bidding logic on Android.
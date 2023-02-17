# Welcome to the S4-FitnessTracker-CoreMotion research!

## Why am I working on this project?
For more school education I choose as specialisation the "Smart mobile" route. We need to make this semester one individual project per 4 weeks so one Android, one IOS and one PWA / hybrid app. To determine a project case when spun a wheel with numbers on it and the number was a project we needed to make.

## What is the project I will be working on in this repo?
I'am going to create a IOS app that keeps track of the following:
* Step counter: total steps the user has made since the last reboot of the device
* Total steps taken this morning
* Total steps taken this whole day

When I completed this app I will try to make the same concept only on an Apple watch. I don't have a Apple watch so I will need to borrow one from school or a friend and if I get that done I will try to incorporate more fitness functionality's to make a more complete app.

## Where do I start?
First i'm going to do some searching on the internet for what I might use to count steps on an IOS device. After that I will write a research on how to use this for my case so the question will be: "How can I use XX to count steps on an IOS device". Then I will determine the criteria like IOS version etc. and write the rest of the research.

## What will I use to count steps using Iphone only?
After I did some searching on Google I found that the Core Motion framework from Apple gives me access to things like accelerometer, gyroscope but most importantly it will give me access to the pedometer. This will only work on Iphones so if I have time I will try to make one that syncs with an Apple watch.

### Source(s):
* https://developer.apple.com/documentation/coremotion

# Research

## What is Core Motion
Core Motion is a framework created by apple to access some hardware of the phone. This framework has the following functionallity: Process accelerometer, gyroscope, pedometer, and environment-related events.

### Source(s):
* https://developer.apple.com/documentation/coremotion
* https://maximbilan.medium.com/how-to-use-core-motion-in-ios-using-swift-1287f7422473

## How can I use Core Motion to count steps on an IOS device
When I look at the official documentation of Core Motion under the tab "pedometer" I see three sections: one for checking of the pedometer is available to use, one for getting live data of the pedometer and one for getting historical data of the pedometer. First we will need to import the Core Motion library:

```swift
import CoreMotion
```

After this we need to create a object of the pedometer class inside of our struct ContentView:

```swift
private let pedometer: CMPedometer = CMPedometer()
```

Now we need to make sure that the pedometer is actually running and we can access its data. First we need to add the permissions. First navigate to project settings -> info and add the "Privacy - Motion Usage Detection" key for the value use something like "This app requires to access motion data".
<img width="871" alt="Screenshot 2023-02-14 at 11 07 46 2" src="https://user-images.githubusercontent.com/43666923/218704626-c12bf68d-6248-41ad-b894-14f500f6225d.png">

After this we will create a @state variable that gets updated when the data gets set again so it create a "live" view.

```swift
    @State private var steps: Int?
```

After this we will need a function to actually check if the pedometer is available that it will return true or false when available or not. We do this by adding the following code.

```swift
    private var isPedometerAvailible: Bool {
        return CMPedometer.isPedometerEventTrackingAvailable() && CMPedometer.isStepCountingAvailable() && CMPedometer.isDistanceAvailable()
    }
```

So now we actually need to initialise the pedometer when the page gets loaded. So we create a function that we call the .onAppear of the VStack component

```swift
.onAppear {
    initializePedometer()
}
``` 

And in the function we will get the steps of the last X days

```swift
    private func initializePedometer() {
        if isPedometerAvailible {
            guard let startDate = Calendar.current.date(byAdding: .day, value: -7, to: Date()) else {
                return
            }
            
            pedometer.queryPedometerData(from: startDate, to: Date()) { data, error in guard let data = data, error == nil else {return}
                steps = data.numberOfSteps.intValue
            }
        }
    }
```

So what does this code do? First it checks the availability of the pedometer on the users phone. After that it makes a date of the current date and subtract 7 days from it. After that it query's the pedometer object to retrieve data from the past seven day. It checks if it actually receives and that it has no errors else it will not set the steps variable.

After having added this code you can configure it to your liking by changing the from: and to: of the queryPedometerData.

### Source(s):
* https://developer.apple.com/documentation/coremotion/cmpedometer
* https://www.youtube.com/watch?v=vDTUuaGbvt8
* https://medium.com/geekculture/simple-pedometer-in-swift-482099cf7bbd


## Criteria
* Needs to support latest version of IOS (16)
* Needs to be able to count steps in background

## Result
After creating some function that query the pedometer data from different times, I added the data to a simple list view to make it a little bit nicer. The result of this is as following. 

<img src="https://user-images.githubusercontent.com/43666923/219607122-ca2e1792-784d-47a8-9fef-dcea703e0a4d.jpeg" width="200" height="400">

In this result I also made it so that the list is refreshable so you can drag from the top to get new data from the pedometer.

## Conclusion
In conclusion, I set out to develop an iOS app that tracks the step count of a user. I found that the Core Motion framework from Apple provides access to the pedometer, which can be used to count steps on iPhones. I provided a detailed guide on how to use Core Motion to count steps. Ultimately, I was able to create an app that displays step count data in a list view.

## Advice
My advice would be to use the Core Motion package when the requirements are to only count the steps of the users iOS phone. When this is the case Core Motion is a fantastic framework to use. It is easy to setup and comes with a lot of functionality out of the box. When the requirement is to not only use the pedometer of a phone but also the one of a watch than I would suggest looking into apple's HealthKit framework.


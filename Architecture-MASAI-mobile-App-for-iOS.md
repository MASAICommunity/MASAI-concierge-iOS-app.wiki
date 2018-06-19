**The iOS App is available starting with version >10**

The iOS App realized via Swift communicates via 4 end systems to provide customers with

1. Chat-,
2. Preferences-,
3. Release and
4. Booking overview functions

![](https://github.com/MASAICommunity/MASAI-concierge-iOS-app/blob/master/Architecture/Architecture_Abb_14.png)

Authentication is performed by Travelfolder Auth0, where the client program library provided by Auth0 is used for handling.

With the received authentication token, the app gets access to the Lambda API and is thus able to retrieve, store and answer customer preferences and release requests.
The authentication token is not required for chat communication, as all participants communicate bi-directionally with an agent.

Communication is encrypted. When a communication is opened, RocketChat (backend) assigns a unique chat ID (=room ID).

The app supports communication via multiple RocketChat instances. The instances are loaded from the Lambda API.

# Architectural Overview

Our project is built using [TypeScript](https://www.typescriptlang.org/) as its main language. It is a strict syntactical superset of JavaScript and adds optional static typing to the language and can prevents potential errors that happen with JavaScript. We used [React.js](https://reactjs.org/) and [Chakra UI](https://chakra-ui.com/) as a component library. React is one of the most popular frontend framework hence there is a lot of materials available. We used Chakra UI as our main UI framework, as they provide easy-to-use, aesthetically pleasing design.

For the backend part, we used [Firebase](https://firebase.google.com/) and [Node.js](https://nodejs.org/en/). Firebase is a platform developed by Google for creating mobile and web application. We chose this mainly because it makes constant deployment very easy and provides comprehensive documents. We mainly used Node.js' NPM for our package management.

# Main APIs / Features

For user authentication, Firebase Authentication was used because it can handles not only normal authentication via email but also log in via other services like Google and Facebook.

As Tandem provides map feature, we needed to choose a map API. We initially wanted to use Google Maps API but it turns out its pricing is rather expensive. So we decided to use [MapQuest API](https://developer.mapquest.com/), which is free and still provides extensive features, such as optimized route searching. 


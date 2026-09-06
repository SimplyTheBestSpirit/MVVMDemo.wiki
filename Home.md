Welcome to the MVVMDemo wiki!
Building an iOS App with MVVM and Clean Architecture: A Practical Guide

[Krishna Prakash](https://medium.com/@krishnaprakashn?source=post_page---byline--16c0fd74ca44---------------------------------------)
Follow
6 min read
·
Aug 12, 2024
381
5
Introduction
In modern iOS app development, choosing the right architecture is crucial for maintaining scalability, testability, and a clean codebase. One of the most popular combinations is the Model-View-ViewModel (MVVM) pattern integrated with Clean Architecture principles. This approach allows developers to separate concerns, making the code easier to maintain and extend.
In this article, we will walk through building a sample iOS app using Swift and SwiftUI, adhering to the MVVM+Clean architecture. By the end of this tutorial, you’ll have a solid understanding of how to structure your projects for clarity and efficiency.
Press enter or click to view image in full size

1. Understanding the Architecture
To effectively build an app using MVVM+Clean architecture, it’s important to understand how each layer functions and interacts with others. Let’s break down the architecture into three main layers: Presentation, Domain, and Data.
Presentation Layer
The Presentation Layer is responsible for everything the user sees and interacts with. This includes views, which display data, and view models, which handle the logic for displaying this data.
Views:
The views in this architecture are typically built using SwiftUI. They are responsible for displaying data and handling user interactions. In SwiftUI, views are declarative, meaning that they are rebuilt every time their state changes.
Press enter or click to view image in full size

Example SwiftUI View
ViewModels:
ViewModels handle the presentation logic and act as intermediaries between the View and the UseCase. They fetch data from UseCases, process it, and expose it in a format that can be easily consumed by the View.
Press enter or click to view image in full size

Example View Model
Domain Layer
The Domain Layer contains the business logic of the app. This layer is independent of any UI or data framework, making it reusable and easy to test.
UseCases:
UseCases encapsulate the specific business rules of your app. They coordinate the flow of data between the repository and the ViewModel, ensuring that the data is processed according to the business logic.
Press enter or click to view image in full size

Example UseCase
Entities:
Entities represent the core business model of your application. They are pure Swift structures or classes that define the properties and behaviour of business objects.
Press enter or click to view image in full size

Example Entity/Model
Data Layer
The Data Layer is responsible for providing data to the Domain Layer, usually by interacting with external APIs or local databases. This layer abstracts away the details of data fetching and storage, allowing the Domain Layer to remain clean and focused on business logic.
Repositories:
Repositories provide a clean API for the Domain Layer to interact with data sources. They hide the complexities of data retrieval and caching, offering a simple interface to the UseCases.
Press enter or click to view image in full size

Example Repository
DataSources: DataSources are responsible for fetching data, either from a remote source (like an API) or a local source (like a database). They are the building blocks that Repositories use to get data.
Press enter or click to view image in full size

Network Service:
Press enter or click to view image in full size

2. Setting Up the Project
Before we dive into the code, let’s set up the project and organize the files according to the MVVM+Clean architecture.
Create a New iOS Project:
Open Xcode and create a new SwiftUI project.
Name your project and select the appropriate options.
2. Organize Your Folder Structure:
Create folders for each layer: Presentation, Domain, and DataLayer.
Within each folder, organize files based on their roles, as shown in the screenshot.
Folder Structure Example:

Folder Structure
Bringing It All Together
Now that we have our layers set up, let’s walk through the flow of data from the Data Layer to the Presentation Layer.
Step 1: The ViewModel requests data from the UseCase.
Step 2: The UseCase interacts with the Repository to fetch the data.
Step 3: The Repository fetches data from the DataSource.
Step 4: The data flows back through the Repository and UseCase to the ViewModel.
Step 5: The ViewModel updates the View with the new data.
This flow ensures a clean separation of concerns, making the app easier to maintain and extend.
Testing
Testing is an essential part of app development. Here’s a brief overview of how to unit test the different layers of the MVVM+Clean architecture.
ViewModels: Test the presentation logic by mocking the UseCases and checking how the ViewModel reacts to different data scenarios.
UseCases: Test the business logic by mocking the Repositories and verifying that the correct data is processed.
Repositories: Test the data fetching logic by mocking the DataSources and ensuring that data is correctly retrieved and processed.
Advantages of Clean Architecture
When implementing Clean Architecture in your iOS app, you will benefit from several key advantages:
Separation of Concerns:
Domain Layer: Focuses on business logic and domain models, making it independent of UI and data sources.
Data Layer: Handles data operations, APIs, and repositories, ensuring that data management is abstracted from other layers.
Presentation Layer: Manages UI and user interactions, making it easy to test and maintain.
2. Testability
Each layer can be tested independently, ensuring higher test coverage and easier debugging.
Use cases in the domain layer can be unit-tested without relying on the data layer or the UI.
3. Scalability
The clear separation of responsibilities makes it easier to scale the app as the project grows.
Adding new features becomes easier as changes in one layer have minimal impact on others.
4. Maintainability
Clean Architecture promotes better code organization, making it easier to maintain and update the codebase.
Changes in business logic or data sources can be handled independently without affecting the UI or other parts of the system.
5. Flexibility
The architecture is flexible enough to handle changes in requirements and technology stacks.
You can switch from REST to GraphQL or change the UI framework without major refactoring.
Potential Challenges
While Clean Architecture offers many advantages, there are some challenges you might face when adopting it:
Initial Complexity: Clean Architecture can introduce some complexity upfront, requiring more boilerplate code and a clearer understanding of the architectural principles.
Learning Curve: Your team might need to invest time in learning and understanding Clean Architecture, especially if they are not familiar with it.
Code Repository
For the complete code of the sample project discussed in this article, visit Git [Download](https://github.com/kittu4ios/MVVM-Clean-Swift.git)
Conclusion
By implementing the MVVM+Clean architecture, you create an iOS app that is not only well-structured but also easy to maintain, test, and extend. This architecture promotes separation of concerns, making the app scalable and resilient to changes.

https://medium.com/@krishnaprakashn/building-an-ios-app-with-mvvm-and-clean-architecture-a-practical-guide-16c0fd74ca44
---
title: Advanced Go for large production applications
level: Advanced
weight: 3
imageAlt: Glasses in front of screens full of source code

overview:
  - title: Audience
    text: |
      Ideally, you have completed workshop 2 and/or have an equivalent experience. You know how to test drive your code (see workshop 2) and know how to use the testing packages well in Go.
  - title: Content
    text: |
      During this 2-day workshop, we cover and use the patterns & topics described below in order to build our own production application along with the corresponding test suite.

      Once learned, those patterns and topics can be replicated across a large number of backend challenges and issues.
  - title: Objectives
    text: |
      Within your backend team, take the lead for the advancement, design and testing of your Go codebase.

      Learn new approaches and introduce your team to new ideas and practices that make your product more manageable, testable, robust and simpler.

topics:
  - title: Go generators
    text: |
      Go generators are often not well known and underused. They offer very robust features. We will use them to automate part of our code.
  - title: Closures and function objects
    text: |
      Learn how to use closure and function objects to your advantage. We will decouple our configuration and improve testing in our application.
  - title: Testing APIs
    text: |
      Take integration testing to the next level! Testing APIs will provide deterministic setup, automatic cleanup and scale when a large number of developers are writing tests.

      We will build our own APIs and client in order to understand all the ways to test our HTTP services.
  - title: Testing, sub-tests and scope
    text: |
      Make your tests like specifications and leverage the scope to avoid data setup repetition.
  - title: Powerful tools from the IO package
    text: |
      Mastering the Go IO package will allow you to implement more robust APIs for your production systems.
  - title: Interface segregation & embedding
    text: |
      Go beyond simple interface design to make your code and tests easier to manage. See how they fit with regular design patterns: template, etc.
  - title: Design patterns with Go
    text: |
      Learn how to leverage known patterns in Go: adapter, template, bridge, etc. For instance we will support multiple providers in our built application.
  - title: Third parties and external APIs
    text: |
      Learn to isolate your third-party clients with Go's internal package mechanism to avoid coupling and leaking.
  - title: Encryption
    text: |
      Encryption is necessary in today's DevOps pipeline. Learn how to provide easy and robust encryption for production application operational pipelines.
  - title: Mocking pitfalls
    text: |
      Learn how mocking can degrade your codebase, and use alternatives.
  - title: Events with Go channels
    text: |
      Build an event-driven pipeline in our workshop production code to learn how to leverage channels and the sync package.
---

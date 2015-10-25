# Overview

The development of this small project followed DDD (Domain Driven Design). The domain is the main focus in particular paying attention to business logic & interactions to be modelled within the domain objects itself.

An entirely opposite philosophy to separating business logic into BO (Business Objects) from SO (Service Objects) where this technique is normally very commonly found in developing traditional multi-layered web applications. 

Here, I wanted it to be fully (well, as full as possible) Object-Oriented. Therefore, business logic and data it acts upon are encapsulated inside the domain model objects.

### Design Patterns

In following good design principles, a number of common Design Patterns were used:

* Singleton
* (Simple) Factory Pattern
* Prototype
* State

### Limitations

Currently, there are a number of technical limitations. The overdose of design patterns. The application could be much well simplified and I could use an Application Framework (like Spring) to overcome this.
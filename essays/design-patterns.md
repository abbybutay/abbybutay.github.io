---
layout: essay
type: essay
title: "Abstraction as a Blueprint: Design Patterns"
date: 2026-12-03
published: true
labels:
  - Software Engineering
  - Design Patterns
---

# Abstraction as a Blueprint: Design Patterns

Design patterns are reusable solutions that act as templates for software design problems, which makes development more easier and saves time. Another helpful thing is that it provides a common language, making it easier for developers to communicate. It may sound similar to code snippets, but design patterns are not code that you can copy and paste. Instead, it's a way to structure your code and adapt proven blueprints to fit the specific problem you're solving.

# No Duplicates Allowed: Singleton

<img class="img-fluid" src="../img/singleton.png">

[Geeks for Geeks](https://www.geeksforgeeks.org/system-design/singleton-design-pattern/) helped me understand the singleton pattern, which is an example of a design pattern. With this, a class has only one instance and has a global access point. 

Advantages:
- One instance with a single point of access can reduce errors caused by multiple instances
- Avoids multiple object creation, saves memory 

Disadvantages:
- May cause tight coupling, multiple classes depend on a global instance (also causes issues with testing)
- Creates hidden dependencies

Something interesting I learned is that multithreading may cause a problem called race condition. This happens when multiple threads access the Singleton instance at the same time. It'll no longer be a singleton since multiple instances will to be created. 

An example of a singleton design pattern is a database connection manager, which uses a single point for database access. This means that a single database connection is used for multiple objects.

# Putting it to Use

In my group project, Manoa Maintenance, we started it by using [a template Next.js application](https://ics-software-engineering.github.io/nextjs-application-template). It's also deployed in Vercel. Prisma is used, which is ORM that allows the application to interact with its PostgreSQL database. Instead of unnecessarily creating new Prisma Client instances throughout the application, different parts of the project can import and reuse a shared instance. This is a demonstrates the singleton pattern because it reuses an existing instance instead of repeatedly creating new ones within the same development runtime.

Here's the line from prisma.ts that gurantees one instance. 

`const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });`

This line of code above means that if `globalForPrisma.prisma` already exists, reuse it. Otherwise, create a new Prisma Client instance.

```
if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

The if statement above saves the Prisma Client instance in the global object during development so it can be reused when Next.js reloads the code.

Although the application reuses a shared Prisma Client instance, this does not mean there is only one instance across the entire deployed website. Vercel can run multiple serverless instances, each with its own Prisma Client. The Singleton implementation primarily helps prevent unnecessary client creation within the same runtime, particularly when developing the website locally. 

## AI Use
ChatGPT was used to help explain prisma.ts.

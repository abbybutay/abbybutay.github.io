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

Design patterns are reusable solutions that act as templates for software design problems, which makes development more easier and saves time. Another helpful thing is that it provides a common language, making it easier for developers to communicate. It may sound similar to code snippets, but desgin patterns are not code that you can copy and paste. Instead, it's a way to structure your code and adapt proven blueprints to fit the specific problem you're solving

# No Duplicates Allowed: Singleton

One example of a design pattern the singleton pattern. With this, a class has only one instance and has a global access point. 

Advantages:
- One instance with a single point of access can reduce errors caused by multiple instances
- Avoids multiple object creation, saves memory 

Disadvantages:
- May cause tight coupling, multiple classes depend on a global instance (also causes issues with testing)
- Creates hidden dependencies

Multithreading may cause a problem called race condition. This happens when multiple threads access the Singleton instance at the same time. It'll no longer be a singleton since multiple instances will to be created. 

An example of a singleton design pattern is a database connection manager, which uses a single point for database access. This means that a single database connection is used for multiple objects.

# Putting it to Use


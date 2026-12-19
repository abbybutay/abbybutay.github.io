---
layout: project
type: project
image: img/mmlogo.png
title: "Manoa Maintenance"
date: 2026
published: true
labels:
  - Software Engineering
  - React
  - Next.js
summary: "A web application to report maintenance issues."
---

<img class="img-fluid" src="../img/mm-photoshop.png">

[Manoa Maintenance](https://manoa-maintenance.vercel.app/) is a web application that allows users to report maintenance issues for awareness. I created this with Byrant Baptista, Justin Carmerlingo, and Peter Nguyen using Next.js, Bootstrap 5, TypeScript, React, PostgreSQL, Prisma, and Vercel. In the website, users will create a account and post any facilities that are under maintenance or broken, such as bathrooms, water fountains, vending machinece, etc. It started as a Next.js application and was later deployed on Vercel. More information about the project can be found [here](https://manoa-maintenance.github.io/). 

My main contributions to the project were designing the landing page, creating the logo, and implementing additional functionality for both administrators and regular users. I spent a considerable amount of time looking for design inspiration because I wanted the landing page to reflect the Manoa campus and the overall theme of our project. I created the logo using Adobe Illustrator and designed a mockup of the landing page in Photoshop before implementing it. This helped me visualize the design and have a clearer idea of how I wanted the final page to look.

Another feature I worked on was the spam reporting system. I implemented a function that allows regular users to report posts as spam, while administrators can remove posts that have been reported as spam. The application also keeps track of how many times each post has been reported. This information is displayed in the administrator's dashboard, allowing administrators to identify posts with multiple spam reports more easily. This makes managing reports more efficient because administrators do not have to manually scroll through every post to identify potential spam.

I learned a lot from working on this project, especially on working with databases. Before this project, I had limited experience managing and retrieving data from a database. Through this experience, I became more familiar with how Prisma and PostgreSQL work together to store and retrieve information. I also learned how different parts of an application depend on the database to display and update information. Overall, this project helped me better understand how the different technologies and components of a web application work together.

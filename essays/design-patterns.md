---
layout: essay
type: essay
title: "Follow the Recipe"
# All dates must be YYYY-MM-DD format!
date: 2026-11-30
published: true
labels:
  - Software Engineering
  - Design Patterns
  - React
  - Next.js
---

## Chef It Up 

I feel as if, after doing my research, I can confidently say that design patterns are one of the most important factors of developing not only good technical environments, but also to improve efficiency and consistency in our everyday lives. Prior to this course, I had no idea what design patterns were, but after working throughout the class assignments and our final project, it's clear to me that design patterns are a crucial tool. 

Let's say we're in a kitchen cooking. A true master chef might be able to throw in a bunch of ingredients and it will probably come out delicious. However, most of us aren't master chefs, and even the best of cooks need a recipe to follow sometimes. Much like design patterns, developers can utilize established, tested, and safe approaches to solve problems in software development. These aren't necessarily full code pieces to copy and paste, but rather a framework or recipe that can guide you closer to a solution. 

## Following a Recipe 

For our final project, our team and I are working on creating a Lost & Found website for students and faculty at the University of Hawai'i at Manoa. Our goal is to establish an easy-to-use application that helps students find their belongings, while also giving them an opportunity to post things they find themselves. We hope that this can one day become an impactful tool for students, and hopefully reunite people with their possessions. 

![UH Manoa Lost & Found Website](https://rikisane.github.io/img/lafdashboard.png)

Though the idea seemed relatively straightforward on paper, there were a lot of little pieces and parts that had to come together perfectly. There were pages, components, databases, all while multiple people were working at the same time. Without some type of organization, this could have definitely become a complete disaster. 

One approach that we took was to use component composition through React and Next.js. Instead of having to recreate the same navigation bars, footers, and overall layout for each page, we combined smaller and reusable components to build our website. For example, our `layout.tsx` file combines components such as Navbar, Footer, and Providers. This is sort of like preparing ingredients before cooking: once everything is prepared, putting the meal together becomes a lot easier. 

Another approach we took was to utilize the Provider Pattern. In our `providers.tsx` file, we used NextAuth's `SessionProvider` to make authentication information available to different components throughout the application. This made it so that components could access information about the current user's session without necessarily needing to manually pass this information through every component. I think this was extremely useful because it maintains organization, especially when the project gets bigger in scale. 


## Don't Ruin the Food

One thing that was one of the most challenging parts was the fact that multiple people were working on this project at the same time. At first, I thought that this would make it easier, but I quickly realized that everyone had their own way of writing and organizing code, meaning we had to find some way to make our individual code integrate smoothly. Back to our kitchen analogy, this is like multiple chefs working together in the same kitchen. If everyone uses different recipes or different brands of ingredients, the final product might not turn out as expected. However, if everyone follows a consistent approach, this approach becomes a lot more manageable. This is one of the most impactful aspects of design patterns, as it provides a common approach that can make collaborating with others a lot easier and smoother. 

## Cooked 

Looking back, I wish I had some sort of understanding of design patterns before starting this course. I believe that this is near the top for most useful factors of software engineering, and that it significantly helps with project flow and efficiency. I wouldn't say that these patterns guarantee perfect code, much like how following a recipe doesn't make you a professional chef. However, having that framework or guidance can make a world of difference. You can have all the ingredients in the world, but without knowing how to put them together, you might just end up with a really expensive bowl of soup. 


*AI Use: AI was used to help with grammatical errors, organization, as well as the overall flow of this essay. Ideas are all my own.*

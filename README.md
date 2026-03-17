             ### REFLECTION QUESTIONS

1. Why is it beneficial to separate your routes, models, and database connection into different directories?

  Separating routes, models, and database logic in an Express.js app using Mongoose keeps the code clean, organized, and easy to maintain. It allows developers to quickly find and fix issues, reuse components, and scale the application without clutter.

2. What is the difference between PUT and PATCH HTTP methods, and which one does your PUT /:id endpoint more closely resemble?

  PUT replaces the entire resource, while PATCH updates only specific fields. In most cases, the PUT /:id endpoint behaves more like PATCH because it typically updates only the fields provided instead of replacing the whole document.

3. In the DELETE route, what is a good practice for the response you send back to the client after a successful deletion? Why?

  A good practice is to return a 204 No Content status or a simple success message, as it clearly indicates successful deletion without sending unnecessary data, making the response lightweight and efficient.          
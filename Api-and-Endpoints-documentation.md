# API DOCUMENTATION <img src="https://keenethics.com/wp-content/uploads/2022/01/rest-api-1.svg" width="100" align="right">

Welcome to the API documentation for the *`next-e-commerce`* project. This document provides a comprehensive guide to the API endpoints and how to interact with them. Please follow the guidelines below to make the most of this documentation.

![Docker Image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20230630120346/What-is-REST-API.png)

## Base URL

The base URL for all API endpoints is: http://localhost:3000 (or the URL you specified during installation).

## API Endpoints

**This structure simplifies navigation through the API and ensures clarity when constructing URLs for specific functionalities.**

> [http://localhost:3000/endpoint](http://localhost:3000)

You can seamlessly switch the example endpoint for various functionalities:

- To access Products: **`/product`**
- To interact with products crud operation: **`/product/create`** ,  **`/product/update/id`**

**Note 1 :** The ID is dynamic so he is changing based on the product you want to edit

**Note 2 :** Explore further by switching the **`endpoint`** for different functionalities.

## In the next table we will go in details of the API endpoint and their features

### Products

| Endpoint       | HTTP Method | Description         | Request Body                    | Response                 | Access Control           |
| -------------- | ----------- | ------------------- | ------------------------------- | ------------------------ | ------------------------ 
| `/user`        | POST        | Add a new user      | User object                     | Newly created user       | Public                   
| `/user/:id`    | DELETE      | Delete a user       | User ID                         | Confirmation of deletion | Authenticated users only 
| `/user/:id`    | GET         | Get a user by ID    | N/A                             | User object              | Public        


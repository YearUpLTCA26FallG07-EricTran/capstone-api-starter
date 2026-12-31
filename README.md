# Video Game Store API

A Spring Boot REST API for an online video game store, backed by a MySQL database.

## What I worked on

- Built the category endpoints (view, add, update and delete). Only admins can make changes.
- Fixed a search bug that hid products that weren't featured.
- Fixed an update bug where stock changes weren't saved.
- Built the shopping cart
- Added View, Add, Change Quantity, and clear
- Shopping cart functions works only if the user is logged in

## Tools

Java, Spring Boot, Spring Data JPA, MySQL, Insomnia, IntelliJ

## How to run it

1. Run the video game store script from the `database` folder in MySQL Workbench.
2. Check the settings in `src/main/resources/application.properties`.
3. Run `ECommerceApplication`. The API starts at `http://localhost:8080`.

## Category endpoints

| Method | URL | Who can use it |
|--------|-----|----------------|
| GET | /categories | Anyone |
| GET | /categories/{id} | Anyone |
| GET | /categories/{id}/products | Anyone |
| POST | /categories | Admin |
| PUT | /categories/{id} | Admin |
| DELETE | /categories/{id} | Admin |

## Screenshots

Home Screen 

<img width="2555" height="1389" alt="image" src="https://github.com/user-attachments/assets/10cc187b-53d6-4f5e-afa1-199c9e361818" />


Insomnia Test

<img width="1511" height="866" alt="image" src="https://github.com/user-attachments/assets/c9330272-c95d-4561-9c84-a4c57bed24d2" />


Cart Test

<img width="2557" height="1384" alt="image" src="https://github.com/user-attachments/assets/721d01d3-1b2a-4d61-8a95-e8e1e3b23c59" />



## Interesting code
<img width="812" height="402" alt="image" src="https://github.com/user-attachments/assets/d6469060-561c-4c1e-b3c3-76211f36bc0f" />


Although this code is pretty simple, I thought it was interesting because of the function of the code. It cheecks whether the product is already in the cart. If it's in the cart, then it adds with a quantity of 1. If it's already in the cart, it increaes the quanitity of the product in the cart by 1 that way theres no duplicates.

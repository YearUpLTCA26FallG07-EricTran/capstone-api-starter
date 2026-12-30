# Video Game Store API

A Spring Boot REST API for an online video game store, backed by a MySQL database.

## What I worked on

- Built the category endpoints (view, add, update and delete). Only admins can make changes.
- Fixed a search bug that hid products that weren't featured.
- Fixed an update bug where stock changes weren't saved.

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

![Home page](images/home.png)

![Insomnia tests](images/insomnia.png)

## Interesting code

TODO: paste a short piece of code here.

TODO: explain in your own words what it does and why you picked it.

# Bookstore Application

A GUI bookstore app with a rewards program. The owner manages books and customers, and customers buy books, earn points and redeem them for discounts.

**Object-oriented design · State design pattern · GUI · File persistence**

## Features

**Owner**
- Add, view and delete books
- Add, view and delete customers

**Customer**
- View name, points, membership status and available books
- Select books with checkboxes
- Buy directly, or redeem points and buy
- See the final cost, updated points and status

**Application**
- Single window: screens are swapped instead of opening new windows
- Data is loaded from `Books.txt` and `Customers.txt` at startup and saved on close
- Errors are shown for invalid logins, empty or badly formatted input, empty selections and unreadable files

## Rewards rules

| Rule | Value |
|---|---|
| Redeeming | 100 points = $1 off |
| Earning | 10 points per $1 of final cost |
| Silver status | Fewer than 1,000 points |
| Gold status | 1,000 points or more |

A discount never takes the total below $0.

## State design pattern

Membership status changes as customers earn and redeem points, so it is modelled with the State pattern instead of repeated conditional checks.

```mermaid
classDiagram
    class Customer
    class CustomerState {
        <<interface>>
    }
    class SilverState
    class GoldState
    Customer --> CustomerState : current state
    CustomerState <|.. SilverState
    CustomerState <|.. GoldState
```

- **Context:** `Customer`
- **State interface:** `CustomerState`
- **Concrete states:** `SilverState`, `GoldState`

## Using the app

1. Launch the application.
2. Log in as the owner with `admin` / `admin` to add books and customers.
3. Log out, then log in as a customer.
4. Select books and choose **Buy** or **Redeem Points and Buy**.

The owner login is a fixed credential set by the course requirements and is not suitable for real-world use.

## Author

**Ridika Tabassum**
Developed for COE 528, Object-Oriented Analysis (2026)

## Design choices

*Magnemite* is a simple Phoenix application that exposes a RESTful API and handles opening accounts for Bipolar Bank.

### Database modelling

*Magnemite*'s got 5 tables:

- `users`: created for authentication purposes.
- `profiles`: keeps track of the information required for opening a bank account; each record belongs to a user.
- `addresses`: keeps track of the customers' addresses; each record belongs to a profile.
- `referral_codes`: stores referral codes generated for customers after they complete their profile and successfully open an account; each record belongs to a profile.
- `account_opening_requests`: keeps track of the customers' account opening requests; each record belongs to a profile.

### Project structure

#### Business logic

All of *Magnemite*'s business logic rests in `lib/magnemite` and is further split into three contexts/domains, which makes up for the application's internal APIs.

```
lib
|-- magnemite
|   |-- accounts
|   |   |-- account_opening_request.ex (schema)
|   |   |-- account_opening_request_query.ex (query)
|   |   |-- account_opening_requests.ex (service)
|   |   |-- account.ex (struct)
|   |-- customers
|   |   |-- profile.ex (schema)
|   |   |-- profile_query.ex (query)
|   |   |-- profiles.ex (service)
|   |   |-- address.ex (schema)
|   |   |-- referral_code.ex (schema)
|   |-- identity
|   |   |-- user.ex (schema)
|   |   |-- users.ex (service)
|   |-- accounts.ex (internal API)
|   |-- customers.ex (internal API)
|   |-- identity.ex (internal API)
|-- magnemite.ex (public API)
```

The `Identity` domain's purpose is authentication; `Accounts` is the application's core context; `Customers` deals with data related to the people who want to open a Bipolar Bank account, including referral codes.

Despite sharing the same database, these domains are self-contained and know only themselves. Their logic is exposed through internal APIs. To avoid cluttering these modules, contexts use a schema + query + service pattern whenever it's possible.

Internal APIs are only put together in `lib/magnemite.ex`, where the `Magnemite` public API rests.
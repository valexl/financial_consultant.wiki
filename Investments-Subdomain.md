# Investments Subdomain

This page includes explanation of investments subdomain. The [first section](#the-list-of-main-tasks-in-this-subdomain) contains the list of important tasks and step by step process of designing app.

The [second section](#application-layers) contains information about application layers and defining which of classes are belonged to each layer. 

The [third section](#the-final-result) contains information about the final result and links to the UML diagram, ruby file with a simple implementation by using this UML diagram. 

## The list of main tasks in this subdomain

First of all let's define the list of available user actions:
1. You can replenish balance to increase amount of money you wanna invest
2. When you open investment position - you have a real price of investment, amount of money you spent for this investment (costs)
3. Net cash is decreased after each costs, but may increase price of your investment
4. During period of live investment may bring you some money (dividends or monthly/daily payments for your apartment)
5. When you close investment you need to count income (price - all costs + all income).
6. We need to count income of income of income of income. So every-time when you close invest position - you have to check costs + income.
7. When income is closed - the money of this income goes to net cash. 
8. You can take profit from your opened investment (not possible for all types but sometimes it's possible) to re-invest it somewhere else with extra risk.

So now let's try to design our domain by using this list use cases + by using OOP patterns.


1. [Replenish the balance](#replenish-the-balance)
2. [Open new investment](#open-new-investment)
3. [Receive earnings](#receive-earnings)
4. [Commit costs](#commit-costs)
5. [Change investment price](#change-investment-price)
6. [Close an investment](#close-an-investment)
7. [Support multi currency](#support-multi-currency) 
8. **[Withdraw cash](#withdraw-cash)**
9. [Show current balance of all your assets](#show-current-balance-of-all-your-investments)
10. [Take investment price difference](#take-investment-price-difference)

PS if you want to see a whole UML diagram go to section [Final result](#final-result)

### BDDD scenarios 

Before we start let's check cucumber scenarios that are used as acceptance tests https://github.com/valexl/financial_consultant/tree/master/bounded_contexts/investments/features. There were designed by using [Examples Mapping approach](https://miro.com/app/board/o9J_lJKLoJU=/)

### Replenish the balance

Time to time we need to replenish the balance of your investments. So expected interface for that might be look like this:

```ruby
money = Money.new(value: 100, currency: "EUR")
Balance.replenish(money)
```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-2.1%20Replenish%20the%20balance.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/replenish_the_balance.rb) to see how it can be implemented in ruby.

### Open new investment

You can open new investment that has initial price. So actually when you open new investment you exchange your free cash for this investment. You have to use only cash for opening new investment. There might be a lot of different type of investments (like apartment, physical gold, stock and etc). So interface for that might be looked like this:

```ruby
balance = Balance.init(cash: Cash.new)
money = Money.new(value: 10000)
balance.replenish(money)

price = Price.new(value: 9000, currency: "USD")
apartment_investment = ApartmentInvestment.new(name: "Rental", initial_price: price, balance: balance)
apartment_investment.open

price = Price.new(value: 100, currency: "USD")
stock_investment = StockInvestment.new(name: "GOOG", initial_price: price, balance: balance)
stock_investment.open
```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-3.1%20Open%20New%20Investment.jpg)


Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/open_new_investment.rb) to see how it can be implemented in ruby.

### Receive earnings

Some of investments may bring some additional earnings (monthly rent payment for apartment or dividends for stock for example). This type of earnings should be tracked on investment layer. 

```ruby
balance = Balance.init(cash: Cash.new)
money = Money.new(value: 10000)
balance.replenish(money)

money = Price.new(value: 9000, currency: "USD")
apartment_investment = ApartmentInvestment.new(name: "Rental", initial_price: money, balance: balance)
apartment_investment.open

money = Price.new(value: 100, currency: "USD")
stock_investment = StockInvestment.new(name: "GOOG", initial_price: money, balance: balance)
stock_investment.open

earnings = Earnings.new(value: 2000)
apartment_investment.receive_earnings(earnings)

```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-4.1%20Commit%20Earnings.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/commit_earnings.rb) to see how it can be implemented in ruby.

### Commit costs

Some type of investment may bring your costs. A good example can be mortgage. We need to provide a way how to track such costs.

```ruby
balance = Balance.init(cash: Cash.new)
money = Money.new(value: 10000)
balance.replenish(money)

money = Price.new(value: 9000, currency: "USD")
apartment_investment = ApartmentInvestment.new(name: "Rental", initial_price: money, balance: balance)
apartment_investment.open

costs = Costs.new(value: 200)
apartment_investment.reimburse_costs(costs)
```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-5.1%20Commit%20Costs.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/commit_costs.rb) to see how it can be implemented in ruby.

### Change investment price

In additional earnings and costs Investment also has dynamical price. It means that initial price that you purchased at the beginning can be changed in both direction (up and down). 

```ruby
money = Money.new(value: 2000, currency: "USD")
investment = StockInvestment.new(name: "GOOG", initial_price: money)
Balance.open_investment(investment)

money = Money.new(value: 2000, currency: "USD")
investment.change_price(money)
```
Here is UML for this part:

![](https://github.com/valexl/financial_consultant/blob/master/docs/UML%20diagrams%20(Investments%20Domain)-6.1%20Change%20Price.jpg?raw=true)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/change_price.rb) to see how it can be implemented in ruby.

### Close an investment

Closing your investment is kinda of process of selling it. So you have to specify price. And then operation of closing will convert current investment into cash. 

```ruby
balance = Balance.init(cash: Cash.new)
money = Money.new(value: 10000)
balance.replenish(money)

money = Price.new(value: 9000, currency: "USD")
apartment_investment = ApartmentInvestment.new(name: "Rental", initial_price: money, balance: balance)
apartment_investment.open

price = Price.new(value: 9500)
apartment_investment.change_price(price)

apartment_investment.close
```

Here is UML for this part:
![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-7.1%20Close%20Investment.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/close_investment.rb) to see how it can be implemented in ruby.

### Support multi currency

All type of your assets can be in different currencies. For now let's assume that we support only RUB, USD and EUR. Here is an example of how to work with that:

```ruby
money_builder = MoneyBuilder.instance
cash = Cash.new(
  default_currency: Currency::RUB, 
  rub_money: money_builder.build_rub(value: 0), 
  usd_money: money_builder.build_usd(value: 0), 
  eur_money: money_builder.build_eur(value: 0), 
)
balance = Balance.init(cash: cash)

money = money_builder.build_usd(value: 1000)
balance.replenish(money)
money = money_builder.build_rub(value: 100000)
balance.replenish(money)
money = money_builder.build_eur(value: 800)
balance.replenish(money)

```

Here is UML for this part:
![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-8.1%20Multi%20currency%20cash.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/multicurrency_cash.rb) to see how it can be implemented in ruby.


###  Withdraw cash

**This task is one of the most important part of this subdomain.**

We need to know when and how much money we can withdraw for usual spendings. The main idea - allow to withdraw only income of income of income of your initial investments. It means that our money structure should be a bit different but from another side it must not change anything regarding public interface of Money object and previous operations that we already defined.

So the first step we need to do is change the structure of `Money` object. It should also contain the list of `MoneyItems` with `value` and `level` where shows the depth of income. Here is object diagram to show how money and money items objects should work together:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-9.2%20Withdraw%20cash%20(objects%20diagram).jpg)

As money object becomes more complicated than it used to be - we need to apply some patterns to create money based objects (there was chosen [builder pattern](https://refactoring.guru/design-patterns/builder)). Here is ruby sample how client can build differnet money objects:

```ruby
money_creator = MoneyCreator.new(MoneyBuilder.new)
money = money_creator.build_rub(value: 1000)

another_money = money_creator.build_rub(value: 100, income_in_percent: 10, income_of_income_in_percent: 2, income_of_income_of_income_in_percent: 0.5)

money.add(another_money)

money_creator = MoneyCreator.new(CostsBuilder.new)
costs = money_creator.build_rub(value: 10, income_in_percent: 10, income_of_income_in_percent: 2, income_of_income_of_income_in_percent: 0.5)

money.subtract(money)
```

Here is UML class diagram describes the process of creation and current structure:
![](https://github.com/valexl/financial_consultant/blob/master/docs/UML%20diagrams%20(Investments%20Domain)-9.1%20Withdraw%20cash%20(Structure%20+%20creation).jpg?raw=true)

Following events storming model to withdraw money we need to fetch information about withdrawable money + apply withdraw operation against this withdrawable money. The interface of that can be like that:

```ruby
money = balance.withdrawable_money_rub
balance.withdraw(money)

money = balance.withdrawable_money_usd
balance.withdraw(money)

money = balance.withdrawable_money_eur
balance.withdraw(money)
```

Here is class diagram described this flow:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-9.3%20Withdraw%20cash.jpg)

**PS currently client is responsible for creating Cash object, however I expect that once we start working with database there will be added repository that will responsible for creating cash and investments objects)**

As we don't change anything regarding public interface the rest parts became the same (with adding some additional methods and updating existing but without design changes)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/withdraw_money.rb) to see how it can be implemented in ruby.

### Show current balance of all your investments

It should be possible to show current balance of all your assets. There are several types of current assets:
- Cash
- Stocks market
- Apartments
- Any other type of investments

A ruby code of that should be like that - 

```
money_creator = MoneyCreator.new(MoneyBuilder.new)
balance_repository = BalanceRepository.instance
balance = balance_repository.fetch_balance(money_creator)

money = money_creator.build_usd(value: 1000000)
balance.replenish(money)

money_creator.builder = PriceBuilder.new

money = money_creator.build_usd(value: 9000)
apartment_investment = ApartmentInvestment.new(name: "Rental", initial_price: money, balance: balance)
apartment_investment.open

money = money_creator.build_usd(value: 1000)
apartment_investment = StockInvestment.new(name: "GOOG", initial_price: money, balance: balance)
apartment_investment.open


balance.total_equity
```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-10.%20Current%20balance%20of%20all%20type%20of%20assets.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/show_current_balance.rb) to see how it can be implemented in ruby.

### Take investment price difference

In case if you want to take some profit and re-invest it to something else - you can do this while investment is opened. Here is an example of public interface for that:

```ruby
money_creator = MoneyCreator.new(MoneyBuilder.new)
balance_repository = BalanceRepository.instance
balance = balance_repository.fetch_balance(money_creator)

money = money_creator.build_usd(value: 1000000)
balance.replenish(money)

money_creator.builder = PriceBuilder.new

money = money_creator.build_usd(value: 9000)
apartment_investment = balance.open_appartment_investment(name: "Rental", price: money)

money = money_creator.build_usd(value: 1000)
stock_investment = balance.open_stock_investment(name: "Rental", price: money)

money = money_creator.build_usd(value: 1100)
stock_investment.change_price(money)

stock_investment.take_profit
```

Here is UML for this part:

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-11.%20Take%20profit.jpg)

Here is [the link](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/take_profit.rb) to see how it can be implemented in ruby.

## Application layers

TODO

## The final result

![](https://raw.githubusercontent.com/valexl/financial_consultant/master/docs/UML%20diagrams%20(Investments%20Domain)-Main.jpg)

If you want to see how it can be implemented in ruby - go to [example/main.rb](https://github.com/valexl/financial_consultant/blob/master/examples/investments%20subdomain/main.rb) file. The link to ruby file with an example how it can be implemented in ruby 


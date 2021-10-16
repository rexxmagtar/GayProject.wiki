Give the following information:
- for each helicopter - the total number of hours that they flew after
capital repairs, and flight time resource
- for each helicopter - a list of completed flights indicating the total weight
transported goods and the number of people for the specified period
- for all helicopters performing special flights - the total number of flights, the total
mass of transported goods, total amount of money earned
- for all helicopters performing regular flights - the total number of flights,
total mass of goods transported, total amount of money earned
- for a helicopter that has completed the maximum number of flights, - all information about
his crew and the amount of money earned
- for the crew that has earned the maximum amount of money - all information about
flights performed by him
- by crew (or crew member), - all information about flights performed by him.

![Use-case diagram](https://github.com/VMTeamBSU/Lab5TPNo-money/blob/master/Diagrams/Use-case.png)

## Scenarios
1. User runs app for the first time
 - 1.1 User registers new Admin profile
 - 1.2 Now user logs in in using his login and password
 - 1.3 Main menu appears

2. User runs already configurated app
 - 2.1 User logins using his name or password
 - 2.2 Main menu appears

3. User Gets requested info
 - 3.1 User chooses option in main menu
 - 3.2 If User has admin permissions 
   - 3.2.1 User can specify the request
 - 3.3 User gets requested info , displayed in console

4. Admin wants to register new user/helicopter/flight
 - 4.1 Admin chooses option "registration"
 - 4.2 Admin chooses the registration type (user,helicopter,flight)
 - 4.3 Admin inserts requested data 
 - 4.4 The registration result is displayed in console
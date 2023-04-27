# Welcome to the TDD-with-Junit5-PART2 
In order to improve the code coverage we need to change our Application logic image given Below refer it.you may even add new feature called **Premium Flight** By simply extending base class and defining behaviour inside it.
 
![image](https://user-images.githubusercontent.com/108732167/234798984-f76fe9cb-e186-4a30-9c6c-2e6d3c97c994.png)

**Changes In Project**

1.We may change addPassenger and removePassenger as Abstract methods & delegate affected implementation to subclasses.

2.The Economy flight Class methods do not contains conditional logic so they are simplified.The same for Business fligt class.

3.we also need to change little of tests as the flight class is now abstract and we initiated new EconomyFlight and BusinessFlight classes.

4.TDD and Junit5 have also helped us to refactor to improve the design and to keep functionality safe.

5.In test also we are making changes that we are segregating the intial tests into four different ones.we would like to verify each of combination's
economy flight,business flight,usual VIP  Passengers.we should see few more things after test including list of passengers and names.

# TDD and its Benefits:-
1.To Summarize the module we have discussed code coverage as it is important quality metric for testing.

2.Flight management application has been tested by moving it to TDD with Junit 5.

3.We have been able to quickly find the Bug that our purpose has been to imporve the code design by refactoring and making sure we are not touching old functionality.

4. we have added tests to cover as much as code as possible.we have ben able to test our fully business logic classes.

5.Now it is Stable and reliable application as Ready.


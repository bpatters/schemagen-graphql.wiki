In this page we are going to talk about being lazy. As in *do nothing you don't have to*, or more specifically don't fetch a large number of relationships when you don't need them. 

First off let's assume you are going to implement a Calendar application that has two views, A month view and a Week view of the following graph:

![](https://github.com/bpatters/schemagen-graphql/blob/master/wiki/images/sampleGraph.png?raw=true)

In the graph above there are several 0..* potentially high plurality relationships. Let's consider the first relationship

Calendar ----> CalendarItem


This is what we call a top level query, and such you would likely handle it simple by exposing a Calendar top level query of:

    @GraphQuery(name="getCalendarItems")
    List<CalendarItem> getCalendarItems(@GraphQLParam("startDate") Date startDate, @GraphQLParam("endDate") Data endDate);


Now let's say you want to populate a Month view which has the following items to display:
* Title
* Date and time of the meeting

You would simply write a query like

    query {
       Calendar {
           getCalendarItems(startDate:1/1/2016, endDate:"1/31/2016") {
                  title
                  dateAndTime
           }
       }
    }


This would call the getCalendarItems endpoint and return only the title and dateTime fields for all calendar items. Not bad, if you had a 100 calendar items for the month and 50 guests for each calendar item (you're a popular person!) you would get  reasonable data set of a list of
[ {"title":"title1", "dateAndTime":"1/1/2016"} ... ]





By default you 
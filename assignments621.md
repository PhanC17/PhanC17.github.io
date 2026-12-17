[← Home](phanc17.github.io)

# OM621-Assignments

Assignment repository for use in the Advanced Visual Analytics class (OM 621) in CSUSM. Repository containing assignments in full detail can found [here](https://github.com/PhanC17/OM621-Assignments/tree/main).

## Transportation Cost Estimation and Forecasting
All three assignments has us taking the role of a consultant for a company that has multiple divisions that require transportation services. But because they use multiple third-party global logistics and transportation companies, they have a hard time budgeting for future transportation costs. This is made especially difficult as the invoices arrive at inconsistent times. This in turn, also makes it difficult to break down costs by division.

### Context

Before we worked with any data, we first had to consider what data we may need and who we would be presenting our findings to. This consideration would guide us on what findings to present and what would be the most effective way to display those findings. We approach this by drafting a 3-minute story to consider *who* we would be presenting our findings to, *what* findings we are presenting, and *how* we would be presenting those findings. The 3-minute story that I wrote is as such:


**"The company has been having difficulties with budgeting for transportation costs as invoices from third-party logistics and transportation companies would often be delayed.  The best way to circumvent the delayed invoice issue would be a method that can forecast transportation costs. The method would consider the shipping habits of all company locations and the shipping companies each location works with. Using past invoices from at least the past 3 years, we can determine the frequency at which each location sends out shipments and for what reason. Knowing this, we can take the historical invoice amounts and the known shipping rates of logistics companies to create a predictive model based on the weight of the shipment and distance to the destination. Not only should this help with day-to-day planning, it should be scalable to quarterly budgets."**


We also had to create a storyboard outlining how we would present our findings in a meeting presentation.

![alt text](/image/assign_images/storyboard.jpg "Storyboard of Presentation")

The storyboard I made represents what would be in the presentation itself, but more developed storyboards would also include notes about the creation process and what needs to be done.

### Data Exploration
With our context established, we get access to the data. We create a few graphs to get a preliminary understanding of the data. One such graph includes a breakdown of the transporation tasks by manufacturing site and transportation region.

![alt text](/image/assign_images/Transactions_by_Site_and_Region.png "Plot of Transportation Transactions Faceted by Manufacturing Site and Transportation Region")

In this graph, we can see that site US77 consistently initiates the most transportation tasks, regardless of the region.

The data, as we receive it, does not have a delay variable. However, the focus of our investigation is the delay between shipping dates and when the invoice is received. So we need to create that variable based on the dates given in the dataset. We can then map the delay against different variables to find any surface trands.

![alt text](/image/assign_images/Distribution_of_Delays_by_Manufacturing_Site.png "Invoice Delay Distribution by Manufacturing Site")

In this graph, we can see that the majority of the transactions from all sites normally have no delay. However, as the delay length increases, the number of transactions starts to reduce and stabilize. Site US77 generally has more transactions that receive more delays, but it still follows the same trend as all the other sites.

![alt text](/image/assign_images/Delay_and_Invoice_Amount_Site.png "Plotting Delay and Invoice Amount Facetted by Manufacturing Site")

If we add invoice amount as a variable, we can see that the delay tends to increase with the invoice amount. It's difficult to see because of the density of the data, with plenty of invoices that don't perfectly follow that trend, but it does seem to be a trend.

![alt text](/image/assign_images/Distribution_of_Delays_by_Mode.png "Invoice Delay Distribution by Transportation Mode")

In this graph, we look at the distribution of invoice delays by transportation mode. We can see that shipping containers that are less than full had the largest range in delays, far more than any other transportation mode. This suggest that this particular transportation mode is actually the facet that has the most invoice delays.

![alt text](/image/assign_images/Average_Invoice_Amounts_over_Time.png)

With the source of the delays understood, we looked to see if there is any seasonality trend to the invoice amounts. We can see that regardless of the transportation mode, there is a clear gradual increase in the invoice amount within the year before it drops again at the turn of the next year. This shows a clear seasonality that we can use for forecasting future invoice amounts.

### Dashboard Creation
With our data investigated, we can now create a Power BI dashboard that can be used to help with forecasting the transportation budget.

![alt text](/image/assign_images/dashboard1.png "Overview Page of Dashboard")

The first page of the dashboard provides a general overview of the invoice amounts and delays. Average delay and total invoice amounts are broken down by manufacturing site, listed by the city that the manufacturing site is based in. The bar chart breaks down the total invoice amount by transportation mode and region. Slicers on the side allows for a better breakdown of the historical data by year and by division.

![alt text](/image/assign_images/dashboard2.png "Delay Analysis Page of Dashboard")

The second page of the dashboard specifically focuses on the delay breakdown. Two of the graphs presents the delay broken down by transportation mode, one being a general distribution and another being an average breakdown. There is also a line chart that displays the average delay length over the course of the year. Slicers on the side allow for a more filtered look at the delay breakdown based on region, site, division, year, and transportation mode.

![alt text](/image/assign_images/dashboard3.png "Forecasting Page of Dashboard")

The third page of the dashboard is a forecast for future invoice amounts based on the average invoice amounts from the historical data. The forecasted amount includes an upper and lower amount for a range of expected costs. Slicers on the side allow for more speacialized forecasting based on region, site, division, and transportation mode.

![alt text](/image/assign_images/dashboard4.png "Information Page of Dashboard")

The final page of the dashboard contains a quick summary of the dashboard, including a glossary of the terms used and notes about the dashboard. It also contains my contact information if the viewer had any questions. The information button on the previous pages all redirect to this page.

[← Home](phanc17.github.io)
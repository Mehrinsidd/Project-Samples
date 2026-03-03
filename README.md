# My-Money-Manager
**Overview**  
A personal finance tracker web application that helps college students build smarter spending habits for life beyond graduation. Users can input their spendings and get a weekly spending analysis, as well as see if they are on track with their self-set monthly budget. The website includes navigation buttons to access the different pages. The Data Input page allows users to set their monthly budget and input their expenses. The Dashboard Page provides a visual representation of the user's spending over a week.  


**Instructions**  
1. Clone project folder in preferred IDE and directory with the following command in the terminal: "git clone https://github.com/cheriansasha/My-Money-Manager.git".
2. Connect to MongoDB locally in MongoDB Compass.
3. Run the server in the project with the following command in the terminal: "node serverMyMoney.js".
4. Navigate to the Data Input page and input the values from the "myMoneyDB.datas.json" file, using the "MonthlyBudget", "Day", "Amount", and "Item" fields. The monthly budget only needs to be inputted once. Make sure to click the "Set Budget" button after inputting the monthly budget and to click the "Add expense" button for each new expense inputted. Once all 7 items are listed, navigate to MongoDB Compass and refresh databases. You should see a new database titled "myMoneyDB" show up with a "datas" collection. The 7 entries should be listed here.
6. Navigate to the Dashboard page. The page is initially empty. Click on the "Import Expenses" button. The page should now have the graph and chart filled in with the data from the MongoDB database that was inputted. Hover over the charts to get specific details. 


**Team Members and Contributions**  
All members contributed to the Home page, CSS styling, and final presentation slides.  
Sasha Cherian: Worked on the HTML and JS for Data Input page.
Hasita Geddada: Worked on the database integration with MongoDB involving the Data Input and Dashboard HTML and JS files.
Manusri Vemulapalli: Worked on the Data Input page and database integration with MongoDB.  
Mehrin Siddiqui: Worked on the HTML and JS for Dashboard page.


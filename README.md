# Stock-market-analysis

Stock market investment decisions require proper analysis of historical price 
movements, trends, and risk factors. Due to the dynamic nature of financial markets, 
manual analysis of stock data becomes complex and time-consuming.
This project presents the design and implementation of an interactive Stock Market Analysis and 
Investment Return Calculator Dashboard using Python. 
The system collects real-time and historical stock data from Yahoo Finance 
and performs multiple analyses such as mean annual growth calculation, trend analysis 
using moving averages, statistical analysis of returns, year-by-year performance 
evaluation, and historical investment return simulation. 
The analysis is carried out on selected major Indian companies, namely Reliance Industries Ltd, ITC Ltd, 
Hindustan Unilever Ltd, and Trent Ltd, which represent diverse sectors of the 
Indian stock market. 
The project also provides an interactive graphical user interface using Plotly and 
ipywidgets, enabling users to visualize and analyze stock performance efficiently. 
The developed system is useful for students, beginners in stock market analysis, and 
investors who want to understand historical stock behavior and evaluate investment 
decisions based on data-driven insights. 
The proposed system emphasizes simplicity, accuracy, and real-time usability by 
integrating live market data with interactive visual analytics.
By allowing users to dynamically select companies, analyze trends, and simulate investment returns, the 
dashboard bridges the gap between theoretical financial concepts and practical market 
analysis. 
This makes the project not only a technical implementation but also a valuable 
learning tool for understanding real-world stock market behavior. 

ARCHITECTURE 
The system is built using a modular architecture with the following components: 
1. Data Acquisition Layer: Uses yfinance API to fetch real-time and historical stock 
data 
2. Data Processing Layer: Pandas-based data manipulation and calculation engine 
3. Visualization Layer: Plotly and Matplotlib for interactive and static charts 
4. User Interface Layer: IPython widgets for interactive dashboard 
5. Analysis Engine: Custom algorithms for growth calculations and statistical 
analysis 

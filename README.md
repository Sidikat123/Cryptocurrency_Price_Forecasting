PROJECT TITLE: CRYPTOCURRENCY PRICE FORECASTING WITH MACHINE LEARNING

This project aims to successfully forecast cryptocurrency prices for the purpose of financial responsibility.


METHODOLOGY

This project will be carried out using the CRISP-DM methodology. This is one of the more popular data science methodologies and is characterized by six important phases, which are as follows:

Business Understanding,

Data Understanding,

Data Preparation,

Data Modelling,

Model Evaluation, and

Model Deployment.

It should be noted that these phases are usually recurrent in nature (i.e., some phases may be repeated). As such, they do not necessarily follow a linear progression.


TOOLS

The tools of use for this project include:

Pandas

NumPy

Matplotlib & Seaborn

Statsmodel

Pandas & NumPy: Pandas is a Python library built upon the NumPy library. The idea behind Pandas is to be able to operate on text data, where NumPy is best suited for numerical operations, irrespective of the fact that it can represent text to some degree.

Matplotlib & Seaborn: Matplotlib and Seaborn are Python libraries for data visualization. Other alternatives include Bokeh and Plotly.

Statsmodel: Statsmodel is a Python library for statistical data analysis and modeling. Unlike libraries like Sci-kit Learn, which is focused on more algorithmic models. data visualization.


PROJECT IMPLEMENTATION VIA CRISP-DM

Business Understanding

Quantum Investments is a well-known quantitative trading firm famed for its cutting-edge quantitative trading strategies and data-driven investment decisions. They aim to improve their financial decisions and operations by the application of machine learning to the task of forecasting cryptocurrency prices.g.

This would be an immense boon to them in the following ways:

Provide insight into possible future directions of market prices,

Obtain an understanding of the important predictors of said market prices.

In order to train the needed machine learning models, the IT team at Quantum Investments will need data that records and describes the state of different cryptocurrency over time. Some of this information would include market capitalization, cryptocurrency prices, total market value etcetera.


DATA UNDERSTANDING

With the Business Understanding out of the way, the next step is to understand the data to be obtained and used for the task. This will involve the process of Exploratory Data Analysis (EDA).

EDA is the process of sifting through data with the goal of extracting insights. These insights allow a better understanding of the available data and what can be done with it. They can also be used for guided preparation of the dataset in the appropriate manner. Just like regular analysis, EDA begins with a set of questions and/or hypotheses. The EDA process will then prove or disprove these hypotheses, and hopefully, reveal other points of inquiry along the way.

The required libraries and packages are imported first. The EDA process is carried out here as shown below. The high-level steps to follow are:

Import the required libraries

Load in the dataset

Analyze and observe its properties.

Missing data

Inconsistent values

Low categorical cardinality

Feature correlations

Time series stationarity

Report on these properties and how they might affect our final solution.

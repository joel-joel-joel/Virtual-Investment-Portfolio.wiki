Welcome to the Personal-Investment-Portfolio-Tracker wiki!

***


Hello, I've listed out the plan for this project in three phases. Feel free to take a look. 

I'll be updating which phase I'm up to periodically for my own tracking.


***


*Project Started - 11 Nov 2025*

**Phase 1:**

> 11 Nov 2025 ---> Entity layer completed

> 12 Nov 2025 ---> Repository layer completed

> 14 Nov 2025 ---> DTO's and mapping completed. User, Account and Transaction service layers implemented

> 15 Nov 2025 ---> Added two new entities (Holding and PortfolioSnapshot), implemented service layers for all entities

> 16 Nov 2025 ---> Implemented portfolio and summary related service layers

> 17 Nov 2025 ---> Added new entity DividendPayment to resolve conflicting data models. Fixed up errors and logic issues across all layers and entities

> 18 Nov 2025 ---> Finished implementation for security (jwt tokens and authentication), custom/global error handling and controllers

> 19 Nov 2025 ---> Implemented testing for service layer. Successfully ensured 100% test pass rate across business logic related methods across services.

> 20 Nov 2025 ---> Implemented testing for control, mapping, websocket and most of integration layer. 100% pass rate.

> 21 Nov 2025 ---> Completed and passed testing for all layers. Implemented Swagger/OpenApi documentation generation and fixed build failure bugs. Cleaned up documentation and formatting throughout all files.

*Phase 1 Completed*

**Phase 2:**

> 27 Nov 2025 ---> Created frontend folder, finished installing dependencies and working out git bugs

> 28 Nov 2025 ---> Started homepage design and layout, implemented color schemes

> 29 Nov 2025 ---> Created more homepage components and cleaned up ui design

> 02 Dec 2025 ---> Finished homepage, created and finished portfolio and search page. Added color coding by sector

> 04 Dec 2025 ---> Finished settings page

> 06 Dec 2025 ---> Finished stock ticker skeleton page

> 07 Dec 2025 ---> Finished up profil and watchlist page

> 08 Dec 2025 ---> Fixed frontend related bugs and started to map backend and frontend REST API points

> 09 Dec 2025 ---> Implemented API connections for some of the frontend features and connected database for login screen and authentication

> 10 Dec 2025 ---> Added external API (Finnhub and MarketAux) for stock information and market news and attempted to map to frontend stock page

> 11 Dec 2025 ---> Debugged API connecton issues with wallet, buy/sell functionalities and allocation pie chart

> 12 Dec 2025 ---> Installed persistent logic for stock's screen transaction history, account summaries and watchlist adding/removing

> 16 Dec 2025 ---> Fixed buy/sell logic, implemented dynamic color coding system and normalized search queries

> 17 Dec 2025 ---> Installed limit order logic and tracking 

> 18 Dec 2025 ---> Implemented holdings information to earning calendar, top movers and top % holdings. Switched MarketAux api to Yahoo finance for news

> 19 Dec 2025 ---> Switched from Finnhub to Yahoo finance for stock candles. Implemented diversfication logic for suggested for you page

> 20 Dec 2025 ---> Switched from expo routing to react navigation. Fixed user registration issue with account security breach.

> 21 Dec 2025 ---> Implemented dark mode and fixed account/user security breach

*Phase 2 Completed*


**Phase 3:**

> 22 Dec 2025 ---> Moved to production build, fixed related bugs in migration

> 23 Dec 2025 ---> Deployed database to Supabase for easy monitoring and editing

> 29 Dec 2025 ---> Deployed backend to Fly.io and implemented EAS build

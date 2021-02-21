# Summary/Purpose
So I'm going to keep this simple and direct, I'm sure it'll mature over time.  

I love baseball, 40+ years of loving baseball.  There honestly isn't a day in decades where you could find me without something baseball related on me, or on the agenda for the day.  My problem is that my baseball knowledge and focus is everywhere on the subject.  I wanted a project that would help me focus it.  I also learned from reading biographies on my technological heroes that you really should have a side hobby that 
1. Focuses on a subject you love
2. Gives you the ability to learn something new that will improve your current career goals
3. Makes some money, even if it's just enough to support the hobby itself.

So that's what this is, and I welcome anyone who can embrace it to join me.

## So What Is It?
After playing DFS (Daily Fantasy Baseball) for a bit, and with old fashioned gambling on sports coming to more states I took an interest in what I could do with baseball.  Can you make money playing DFS or gambling on baseball?  The short answer is yes.  Can you make tons of money fast?  No (I mean, I'm sure there are those that do, and more power to them.  I however have no clue how to do that). I however did learn that making modest money was very possible.  Allowing that modest money to compound and grow off that process on a daily basis is absolutely possible.  
> The problem?  
> > 1. It's too hard, 
> > 2. It's time consuming
> > 3. It's time of day dependent
> > 4. It takes the fun out of being a fan of the game as you are too busy focusing on everything else.

So what if I made watching baseball games an easy and passive way to make money?  That takes care of goals 1 & 3

Now for 2(learn something), as an information technology professional the landscape is always changing.  There is always new skills to learn, new tools, new frameworks, and so on.  I personally need to become more knowledgeable on AWS.  So why don't I build an application, a database and a website hosted on AWS that allows me to skim enough money off games to pay for the infrastructure and the learning experience?  With the hopes it might gain enough that it can even pay for a few beers and tickets to the ballpark. 

It also has the perk of teaching me about IAM policies,roles, cloud trails/watch, and so much more as I grow it.

The natural question that comes is why not aim bigger?  Why not aim to make big money?  The answer is simple, the sports books have already min max'd baseball and had teams of geeks who have homogenized the lines against that.  You can't get what's called the EV to do it, and when you start betting enough/winning enough they will stop taking the bets from you that do.  How do I know?  I've read enough books, listened to enough podcasts, and met enough gamblers and DFS guys to know.  If you figure out a way around it, great.  If you use my code or collaboration of code to do it, then all I ask is you share the knowledge enough that we can improve what we got.  

This is the long winded way of saying this isn't a get rich quick play, I don't have the secret sauce and won't be trying to get there.  Learn to code, learn AWS, enjoy some baseball, don't go in debt doing it.  Make sense?

## Okay So What's the Plan?
I've read some of the best books on baseball statistics, odds, managing teams, and so on.  They all have different takes, but believe it or not a couple books hit all the basics and tell you everything you need to know to get started.  "The Book" and Statistical Sports Models in Excel 1&2.  Taking what's available in those 3 books and combining them along with some basic knowledge of how sports betting works an average to better than average model can be made.  I took the 2019 and 2020 seasons and ran them through this model on a week by week increment focusing on predicting who was going to win and the the total runs scored with a 70% accuracy, both are called the Money Line, Over/Under and Spread Bets.  Which is enough to turn a profit, and enough for me to want to start this project.  The downside is the data entry takes hours.  I have a job, I have kids, I like to actually spend time with them and actually watch the games.  So I need to take what I have in spreadsheet form and automate it.  Then I need to find ways to lock down my changes, but allow others to dabble with what I've built and see if they can improve it.  I also want to allow my non geeky friends be able to use it as well.  Welcome to the project, an application, a database, and a website portal front end.

Timeline in Phases (as time in my busy schedule is relative and as a Project Manager I know dates are for suckers)

[Phase 1 - Database Discovery](https://github.com/jcpower/baseball/wiki/Phase-1---Database-Selection)
> Goal: Find the right database and automated way to feed it game day data.
> > Requirements
> > > 1. Needs to be able to take in baseball stats via an API
> > > 2. Needs to be able to allow excel formula like queries to it (numbers need to be added/subtracted/averaged/Sent through macros to get R^2 and its error value). See ZSD model if you have the books, I've modified from it but you should look/read it to understand where I'm trying to head.
> > > 3. Needs a way to perform the calculations that the "Solver" and do Regression analysis add ons for excel do.
Optional/Nice to Have
> Being able to export to excel in the right column and rows with the formulas either in place or making it easy to dump into the original sheets for validation.
Deliverables: 
* Identify the right Database

[Phase 2 - Database Setup and API Integration](https://github.com/jcpower/baseball/wiki/Phase-2---Database-Setup-and-API-Integration)
> Goal: Setup the infrastructure and the API to get basic baseball stats flowing into the database

Phase 3 - Import Excel formulas and replicate Solver and Regression functionality using the database functions or programmatically

Phase 4 - Setup Webserver/Frontend
> Goal: 

Phase 5 - Authentication and Dashboards

Phase 6 - Mobile app variant

Phase 7 - ???

If you made it this far, watch the page in the upper right corner.  I'm not asking you to do anything at this point, but knowing there are people out there that are interested keeps me going.
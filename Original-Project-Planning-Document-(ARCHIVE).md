# InStock 

## Overview

InStock is a web application (for now) that lets users determine whether their local stores have certain items in stock. The problem this app seeks to address is that many small stores do not have sophisticated POI systems that allow customers to see their stock remotely. Instead, customers must physically visit the store to see if what they want is in stock. 

InStock remedies this problem by crowdsourcing data: if a certain number of users submit reports that a given store has an item in stock, a badge will appear on top of that store's location on a map visible to all users. While this isn't a 100% guarantee that a store has the item, it's a pretty good indicator.

## Technologies

InStock is built with the MERN stack (MongoDB, Express, React and Node.js). Maps are handled with the Google Maps Javascript API.

## MVPs:
* User authentication - users can sign up, log in and log out. Signing up/logging in requires a unique email and strong password.
* Reports - users can indicate a store has an item in stock.
* Report Approvals - users can give a thumbs up if a report is accurate.
* Stock Map 1 - users can view a map with badges indicating items in stock
* Stock Map 2 - users can add reports from the frontend and see the map update in response
* Search - users can enter a physical address and re-center the map on said address
* Verified Users - a representative of a particular store can become a verified user whose confirmation of a particular report is weighted higher than the average user.

* Advanced features: real-time map updating via WebSockets, search by recency, 

## Group Members
* TPM/Flex - Jared Kaneshiro
* Frontend - Taylor Wofford
* Backend - Solomon Manyaga
* Google Maps API Integration - Ben Hsieh

## Timeline

### Day 1 (4/20/2020)
* Jared - wireframes, debugging, control workflow
* Taylor - create frontend state shape and design splash page
* Solomon - set up backend and write user auth
* Ben - create Google Maps proof of concept

### Day 2 (4/21/2020)
* Jared - debugging, control workflow
* Taylor - frontend for reports
* Solomon - backend for for reports
* Ben - create Google Maps proof of concept
* Taylor, Jared - deploy app to Heroku

### Day 3 (4/22/2020)
* Jared - debugging, control workflow, update wiki, add google maps api key to heroku
* Taylor, Solomon - debug auth and reports (backend -> frontend)
* Taylor - CSS styling for splash page and auth
* Solomon - report approvals backend
* Ben - user can change central location based on address

### Day 4 (4/23/2020)
* Jared - debugging, control workflow
* Taylor - CSS styling for reports, allow user to login on signup
* Solomon, Taylor, Ben - work on connecting reports to map markers
* Solomon, Taylor - allow users to see report approval counts on report markers
* Ben - user can pin a report to store

### Day 5 (4/24/2020)
* Jared - debugging, control workflow 
* Solomon, Taylor - add verified user feature (need a stores model with users and places)
* Ben - user can pin a report to store

# InStock 

## Overview

InStock is a web application (for now) that lets users determine whether their local stores have certain items in stock. The problem this app seeks to address is that many small stores do not have sophisticated POI systems that allow customers to see their stock remotely. Instead, customers must physically visit the store to see if what they want is in stock. InStock remedies by crowdsourcing data: if a certain number of users submit reports that a given store has an item in stock, a badge will appear on top of that store's location on a map visible to all users. While this isn't a 100% guarantee that a store has the item, it's a pretty good indicator.

## Technologies

InStock is built with the MERN stack (MongoDB, Express, React and Node.js). Maps are handled with the Google Maps Javascript API.

## MVPs:
* User authentication - users can sign up, log in and log out. Signing up/logging in requires a unique email and strong password.
* Stores - users can submit reports that stores are in-stock. Reports enter both frontend state and the database on the backend.
* Reports - users can indicate a store has an item in stock. Other users can comment on that report.
* Stock Map 1 - users can view a map with badges indicating stores in stock
* Stock Map 2 - users can add reports from the frontend and see the map update in response
* Search - users can enter a physical address and re-center the map on said address
* Advanced features: real-time map updating via WebSockets, search by recency

## Group Members
* TPM/Flex - Jared Kaneshiro
* Frontend - Taylor Wofford
* Backend - Solomon Manyaga
* Google Maps API Integration - Ben Hsieh

## Timeline

### Day 1 (4/20/2020)
* Jared - wireframes
* Taylor - create frontend state shape and design splash page
* Solomon - set up backend and write user auth
* Ben - create Google Maps proof of concept

### Day 2 (4/21/2020)
* Jared - write tests, control workflow
* Taylor - create React/Redux frontend files
* Solomon - create controllers
* Ben - reports from maps (?)

### Day 3 (4/22/2020)
* All - test frontend/backend integration, display, usability

### Day 4 (4/23/2020)
* Fix bugs, work on advanced features

### Day 5 (4/24/2020)
* Fix bugs, work on advanced features

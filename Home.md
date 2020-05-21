[Live](https://nstockapp.herokuapp.com/) | [GitHub](https://github.com/Solomon-T/instock)

## Overview

InStock is an application that lets users determine whether their local stores have certain items in stock. The problem InStock seeks to address is that many small stores do not have sophisticated POI systems that allow customers to see their stock remotely. Instead, customers must physically visit the store to see if what they want is in stock. 

InStock remedies this problem by crowdsourcing data: after a user submits a report of an item being in stock at a particular location, other users can confirm or deny that the item is, in fact, in stock. Each kind of item has a unique icon for its marker which has a badge indicating how many people have confirmed the report. Users can also filter the results by how recently they were made.

Users can deduce the validity of the report based on how recently they were made and the number of confirmations.

## Technologies

InStock is built with the MERN stack (MongoDB, Express, React and Node.js). Frontend state is handled with Redux. Maps are handled with the Google Maps Javascript API via the [React Google Maps Library](https://tomchentw.github.io/react-google-maps/).

## Group Members
* Technical Project Manager/Flex - Jared Kaneshiro
* Frontend - Taylor Wofford
* Backend - Solomon Manyaga
* Google Maps API Integration - Ben Hsieh

## MVP 1 Goals:
* User authentication - users can sign up, log in and log out. Signing up/logging in requires a unique email and strong password.
* Reports - users can indicate a store has an item in stock.
* Report Approvals - users can give a thumbs up if a report is accurate.
* Stock Map 1 - users can view a map with badges indicating items in stock
* Stock Map 2 - users can add reports from the frontend and see the map update in response
* Search - users can enter a physical address and re-center the map on said address
* ~Verified Users - a representative of a particular store can become a verified user whose confirmation of a particular report is weighted higher than the average user.~ (Were not able to implement this feature.)

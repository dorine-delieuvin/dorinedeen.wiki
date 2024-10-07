# Dorinedeen.com - UI Testing
Welcome to the Dorinedeen wiki!

## Context
This project aims to automate the UI testing of the WordPress website [dorinedeen.wordpress.com](https://dorinedeen.wordpress.com/).
This website is my own, which I used when working as a freelance artist. It is now used as a portfolio and QA testing material.
With the domain dorinedeen.com being about to expire, this automated script was created to monitor that the transition from "dorinedeen.com" to "dorinedeen.wordpress.com" does not break any links.

## Tools and Project Structure
The script uses Python 3.12, with Pytest and Playwright as automation frameworks.

The project is split into one testing script per webpage, plus one script for content displayed across the whole website and the cookie banner, which is meant to display only on the first visit (or until the "Accept" button is selected).

## Files Overview
- The pytest.ini file lists the tags used for the tests.
- The conftest.py file contains only one fixture, returning the website URL.
- Each testing file (all but "test_misc.py") has a variable "page_name" at the top of the script accepting a string, which is the name of the page tested.
- Each testing file has a "before_each_after_each" fixture at the start of the script to navigate to the tested page before each test.
- When tests use parametrization, the data used for the parametrization are located at the top of the script, just before the "before_each_test" fixture. The data set structures are described in a comment.

## Final Words
That's about all there is to say, as it's not a huge project.
Do not hesitate to contact me on [LinkedIn](https://www.linkedin.com/in/dorine-delieuvin/) if you have any questions about any of it.
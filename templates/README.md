# Car Price Predictor

## Frontend Preview

![Frontend Preview](![Screenshot 2026-05-01 152403.png](../Screenshot%202026-05-01%20152403.png))

## Project Overview

* This is a web-based application that predicts car prices
* It takes user input and returns the predicted price instantly
* The project combines Machine Learning with Web Development
* Linear Regression model is used for prediction

## Frontend

* Built using HTML, CSS, Bootstrap, and JavaScript
* Clean and responsive user interface using Bootstrap
* Form inputs include:

  * Company
  * Car Model
  * Year of Purchase
  * Fuel Type
  * Kilometers Driven
* Dynamic dropdown for car models based on selected company
* JavaScript used for interactivity
* AJAX used to send data without reloading the page

## Backend

* Developed using Flask in Python
* Handles routing and server-side logic
* Receives user input through POST request
* Processes input data and sends it to the ML model
* Returns predicted price to frontend

## Machine Learning Model

* Model used: Linear Regression
* Trained on car dataset
* Features used:

  * Company
  * Model
  * Year
  * Fuel Type
  * Kilometers Driven
* Predicts approximate car price based on input

## Dataset

* Contains car details required for training
* Used to train Linear Regression model
* Can be updated to improve accuracy

## Frontend and Backend Integration

* Connected using Flask routes
* JavaScript sends form data using AJAX
* Backend processes request and returns prediction
* Result displayed without page refresh

## Project Structure

* app.py → Backend logic
* templates folder → HTML files
* static folder → CSS and other files
* model file → Trained ML model

## Steps to Build the Project

* Collect and clean dataset
* Train Linear Regression model
* Build Flask backend
* Design frontend using HTML, CSS, Bootstrap
* Add JavaScript for interaction
* Connect frontend and backend
* Test the application

## Future Improvements

* Improve model accuracy
* Enhance UI design
* Deploy project online
* Add more features

## Conclusion

* This project shows integration of Machine Learning and Web Development
* Demonstrates real-world application building
* Useful for learning full-stack ML projects

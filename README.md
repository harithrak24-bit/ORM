# Ex01 Django ORM Web Application
## Date:

## AIM
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).

## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM

from django.db import models


class Car(models.Model):
    car_name = models.CharField(max_length=100)
    brand = models.CharField(max_length=100)
    model_year = models.IntegerField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    color = models.CharField(max_length=50)

    def __str__(self):
        return self.car_name



## OUTPUT

<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/aaf76f17-33bd-41c3-98a0-f9318c1fea3d" />



## RESULT
Thus the program for creating car inventory database database using ORM hass been executed successfully

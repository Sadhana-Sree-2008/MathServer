# Ex.03 Design a Website for Server Side Processing
## Date:08/12/2026

## AIM:
 To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side. 


## FORMULA:
P = I<sup>2</sup>R
<br> P --> Power (in watts)
<br> I --> Intensity
<br> R --> Resistance

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Create python programs for views and urls to perform server side processing.

### Step 5:
Create a HTML file to implement form based input and output.

### Step 6:
Publish the website in the given URL.

## PROGRAM :
```

from django.shortcuts import render

def surfacearea(request):
    context = {
        'area': '0',
        'r': '0',
        'h': '0'
    }

    if request.method == 'POST':
        r = request.POST.get('radius', '0')
        h = request.POST.get('height', '0')

        area = 2 * 3.14 * int(r) * (int(r) + int(h))

        context['area'] = round(area, 2)
        context['r'] = r
        context['h'] = h

    return render(request, 'mathapp/math.html', context)

from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('cylinder/', views.surfacearea, name="surfacearea"),
    path('', views.surfacearea, name="home"),
]

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Cylinder Surface Area</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <style>
        body {
            background-color: #f5d6e6;
            font-family: Arial, sans-serif;
        }

        .edge {
            width: 100%;
            padding-top: 100px;
            text-align: center;
        }

        .box {
            display: inline-block;
            border: 3px solid #ffffff;
            border-radius: 15px;
            width: 500px;
            min-height: 300px;
            font-size: 20px;
            background-color: #654ea3;
        }

        .formelt {
            color: white;
            text-align: center;
            margin-top: 12px;
            margin-bottom: 10px;
        }

        h1 {
            color: #ffdf6c;
            padding-top: 20px;
        }

        input {
            padding: 5px;
            border-radius: 5px;
            border: none;
        }

        input[type="submit"] {
            background-color: #ffdf6c;
            padding: 8px 20px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="edge">
    <div class="box">

        <h1>Surface Area of Cylinder</h1>

        <form method="POST">
            {% csrf_token %}

            <div class="formelt">
                Radius:
                <input type="text" name="radius" value="{{r}}"> m
            </div>

            <div class="formelt">
                Height:
                <input type="text" name="height" value="{{h}}"> m
            </div>

            <div class="formelt">
                <input type="submit" value="Calculate Area">
            </div>

            <div class="formelt">
                Surface Area:
                <input type="text" value="{{area}}" readonly> m<sup>2</sup>
            </div>

        </form>

    </div>
</div>

</body>
</html>
```
## SERVER SIDE PROCESSING:
<img width="1062" height="536" alt="Screenshot 2026-12-08 123623" src="https://github.com/user-attachments/assets/2823cc15-1ce7-49d8-a512-44c1a4d565cf" />


## OUTPUT:
<img width="988" height="652" alt="Screenshot 2026-12-08 123945" src="https://github.com/user-attachments/assets/346c4ada-c404-472b-a240-2b7bf78c9b40" />


## RESULT:
The program for performing server side processing is completed successfully.

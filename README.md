# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:04/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
moodels.py
```
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```

admin.py
```
from django.contrib import admin
from .models import Student

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ('id', 'name', 'email')
    search_fields = ('name', 'email')
```

urls.py\mathapp
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add_student, name='add'),
    path('update/<int:id>/', views.update_student, name='update'),
    path('delete/<int:id>/', views.delete_student, name='delete'),
]

```

urls.py\student
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('mathapp.urls')),
]

```

views.py
```
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    students = Student.objects.all()
    edit_id = request.GET.get('edit')
    edit_student = None

    if edit_id:
        edit_student = get_object_or_404(Student, id=edit_id)

    context = {
        'students': students,
        'edit_student': edit_student
    }

    return render(request, 'mathapp/math.html', context)


def add_student(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        email = request.POST.get('email')

        Student.objects.create(name=name, email=email)

    return redirect('home')


def update_student(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST.get('name')
        student.email = request.POST.get('email')
        student.save()

    return redirect('home')


def delete_student(request, id):
    student = get_object_or_404(Student, id=id)
    student.delete()

    return redirect('home')

```

math.html
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Student CRUD</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 750px; margin: 40px auto; }
    form { margin-bottom: 24px; padding: 16px; border: 1px solid #ccc; border-radius: 6px; }
    input { padding: 8px; margin-right: 8px; }
    button { padding: 8px 14px; cursor: pointer; }
    table { width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid #ddd; padding: 10px; text-align: left; }
    .inline-form { display: inline; border: none; padding: 0; margin: 0; }
  </style>
</head>
<body>
  <h1>Student Management</h1>

  {% if edit_student %}
    <h2>Update Student (ID: {{ edit_student.id }})</h2>
    <form method="POST" action="{% url 'update' edit_student.id %}">
      {% csrf_token %}
      <input type="text" name="name" value="{{ edit_student.name }}" required />
      <input type="email" name="email" value="{{ edit_student.email }}" required />
      <button type="submit">Update Student</button>
      <a href="{% url 'home' %}">Cancel</a>
    </form>
  {% else %}
    <h2>Add Student</h2>
    <form method="POST" action="{% url 'add' %}">
      {% csrf_token %}
      <input type="text" name="name" placeholder="Student Name" required />
      <input type="email" name="email" placeholder="Student Email" required />
      <button type="submit">Add Student</button>
    </form>
  {% endif %}

  <h2>All Students (View)</h2>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      {% for s in students %}
        <tr>
          <td>{{ s.id }}</td>
          <td>{{ s.name }}</td>
          <td>{{ s.email }}</td>
          <td>
            <a href="{% url 'home' %}?edit={{ s.id }}">
              <button type="button">Update</button>
            </a>
            <form class="inline-form" method="POST" action="{% url 'delete' s.id %}">
              {% csrf_token %}
              <button type="submit">Delete</button>
            </form>
          </td>
        </tr>
      {% empty %}
        <tr>
          <td colspan="4">No student records found.</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
</body>
</html>
```


## OUTPUT
Adding student
<img width="1176" height="692" alt="Screenshot 2026-12-04 095710" src="https://github.com/user-attachments/assets/43f37d41-1964-4ab5-9fb2-c25826dbabba" />


Updating student
<img width="1060" height="691" alt="Screenshot 2026-12-04 095813" src="https://github.com/user-attachments/assets/a7d43a67-e0d7-4755-92c6-c1af6b066208" />


Deleting student
<img width="1052" height="633" alt="Screenshot 2026-12-04 095835" src="https://github.com/user-attachments/assets/918754b0-8859-4166-9d2b-b2913431cd3a" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.





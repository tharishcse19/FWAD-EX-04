EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM
"""Django's command-line utility for administrative tasks."""
import os
import sys


def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'CollegeProject.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == '__main__':
    main()

OUTPUT
<img width="1606" height="977" alt="Screenshot 2026-12-08 110932" src="https://github.com/user-attachments/assets/a5c53724-c1ff-45b4-b8ac-858b4395339f" />


RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.



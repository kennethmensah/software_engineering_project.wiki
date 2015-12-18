This wiki is designed for developers who want to use the Nurse Task Manager System

# DistrictTask class

This class interfaces with the database to perform functions such as assigning a task from the district level by an administrator, searching for a specific a task or viewing details of all tasks.

Below is an illustration of how to use the add_district_task() method:

    First import the district_task.php file into your project:

    eg. require_once '../path/to/your/folder/district_task.php'

    Then create an instance of the district_task class:

    $newDistrictTask = new district_Task().

    Then assign the parameters of the district task you want to add:

    eg. $taskTitle = 'Vaccination'

    $taskDesc = 'Vaccinate 30 Children at Nima Community Clinic'

    $clinics = 'Lister,St. Joseph's, Tema Comm 7'

    $date = '2015-12-16'

    Next call the addClinicTask as follows:

    $newDistrictTask->add_district_task($taskTitle, $taskDesc,$clinics, $date )
 
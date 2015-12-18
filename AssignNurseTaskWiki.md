``This Wiki is a user's manual for developer's who want to use the Nurses Task Manager System.

# Clinic_Task class
This class interfaces with the database to perform functions such as 
assigning a task, viewing a task or updating a task detail.

Below is an illustration of how to use the addClinicTask() method:

1. First import the clinic_task.php file into your project:


    eg. require_once '../path/to/your/folder/clinic_task.php'

2. Then create an instance of the Clinic_Task class:


     $clinicTask = new Clinic_Task().


3. Then assign the parameters of the task you want to add:


   eg.
   $title = 'Vaccination'


   $desc = 'Vaccinate 30 Children at Nima Community Clinic'


   $nurse_id = <id of the nurse that you wish to assign the task to> eg 1

   $assigned_by = <id of person assigning the task> eg. 1

   $due_date = 12-12-2015

   $due_time = 12:00AM

   $clinic = <id of clinic> eg. 1



4. Next call the addClinicTask as follows:

   $clinicTask->addClinicTask($title, $desc, $nurse_id, $assigned_by, $due_date, $due_time, $clinic )
  

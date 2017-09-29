![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506689972/Screenshot_from_2017-09-29_08-58-42_eigmtt.png)

As you can see from the above database diagram, the person table has one to many relationships with with job, work_experience, and education_achievement: many different jobs can belong to one person, and one person can have many different jobs.  Person also has many to many relationships with role and skill.

#### One to Many
* person-job: ie one person can have many different jobs, and many different jobs can belong to one person
* person-education_achievement
* person-work_experience

#### Many to Many
* person-skill: ie many different people can have many different skills, and many different skills can belong to many different people
* person-role
* skill-job
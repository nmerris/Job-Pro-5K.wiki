![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506689972/Screenshot_from_2017-09-29_08-58-42_eigmtt.png)

Above: 'organic' style database diagram of all tables used in this app

#### One to Many Relationships
* _person-job_: ie one person can have many different jobs, and many different jobs can belong to one person
* _person-education_achievement_
* _person-work_experience_

#### Many to Many Relationships
* _person-skill_: ie many different people can have many different skills, and many different skills can belong to many different people
* _person-role_
* _skill-job_

#### Notes
I wrote custom helper methods as necessary in my Models, for example:  
`public String getFullName() { return nameFirst + " " + nameLast; }`  
returns the full name of the Person in question

I also had Person implement Comparable, so I could conveniently sort collections of Person:  
    `// compare by last name, sort in ascending order`   
    `@Override`   
    `public int compareTo(Person other) {`   
        `return getNameLast().compareToIgnoreCase(other.getNameLast());`   
    `}`   

Below: all the fields, with validation annotations, for Person
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506693658/Screenshot_from_2017-09-29_10-00-08_dvsqdp.png)
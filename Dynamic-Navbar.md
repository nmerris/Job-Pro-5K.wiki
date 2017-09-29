I decided to use the standard fixed Bootstrap navbar, but I wanted to make it stand out, and to provide some useful information to the user.  I was not allowed to use Javascript for this project, so I devised a way to pass the state of the navbar from each HTML page.

I created a NavBarState class that holds all the information my nav bar needs to function, then passed it to my Thymeleaf fragments file as a fragment argument.  I wanted to explain why and how I did this here.. this was not required for my final solo project, but I always try to go the extra distance when I do anything.  It was a lot of work getting this done, but I learned a TON in the process, and my app is considerably nicer as a result.  I also wanted to demonstrate my attentiveness to detail and writing clean, well commented code.  Thank you for taking the time to read about my fancy navbar!

Below: the fields I used in my NavBarState class
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506694116/Screenshot_from_2017-09-29_10-08-00_v2gg8h.png)

Below: my Thymeleaf fragments file making use of the NavBarState object
![](http://res.cloudinary.com/umechan-cloud/image/upload/v1506694481/Screenshot_from_2017-09-29_10-13-34_tnebkg.png)

Below: the method I wrote to help me conveniently set the nav bar state data, used in MainController
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506694940/Screenshot_from_2017-09-29_10-20-02_piaiib.png)

Below: this app is mobile ready!  The tables become scrollable at small and the navbar collapses under 992px
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506695839/Screenshot_from_2017-09-29_10-36-04_tpti3i.png)
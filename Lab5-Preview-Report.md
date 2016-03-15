## Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

## Accelerometers
* **Introduction**   
Accelerometers are devices that measures proper acceleration("g-force"). It can be used for navigation systems for aircraft and missiles, detecting and monitoring vibration. Even the smart phones that we take everyday have accelerometers so that images on screens are always displayed upright.   
There are different types of accelerometers, some examples are like:   
   
### Mechanical Accelerometers   
They have something like a mass attached to a spring inside an outer case. When they accelerate, the case moves off immediately but the mass lags behind and the spring stretches with a force that corresponds to the acceleration.   
![mec](http://cdn4.explainthatstuff.com/mechanical-accelerometer.png)   
   
### Capacitive Accelerometer
In capacitive accelerometer, the mass is attached to a potentiometer (variable resistor), a bit like a volume control, which turns an electric current up or down according to the size of the force acting on it.   
![cap](http://cdn4.explainthatstuff.com/capacitive-accelerometer.png)
* **Related parts of our labs**   
In this lab, we will use FRDM-KL25Z to capture data, and maybe we can use it in our midterm project!

## Web framework like ruby on rails, django, etc.
* **Introduction**   
A web framework is a software framework that is designed to support the development of web applications. Web frameworks aim to alleviate the overhead associated with common activities performed in web development.  
    **Django**  
Django is a free and open-source web framework, written in Python, which follows the model–view–controller (MVC). It is maintained by the Django Software Foundation (DSF).    
    * What's the advantages of Djando?  
    Djando follow explicit is betten than implicit(a core principle of Python), resulting in code that is very readable even for people that are not familiar with the framework. A project in Django is organized around apps.  Each app has its own models, controllers, views and tests and feels like a small project. Django projects are basically a collection of apps, with each app being responsible for a particular subsystem.  

    **Ruby on rails**   
Ruby on Rails is a web application framework written in Ruby under MIT License. It is a model–view–controller (MVC) framework, providing default structures for a database, a web service, and web pages. It encourages the use of web standards such as JSON or XML for data transfer, and HTML, CSS and JavaScript for display and user interfacing.   
    * What are the Benefits of Ruby on Rails?   
Rails is as close to English as it gets. It uses what’s known as an internal DSL(Domain-specific language), extending Ruby with its own semantics. Constructing a DSL is always dangerous as you are effectively developing a new language.   

* **Related parts of our labs**   
In this lab, we will have to setup an httpd server on Nitrogen6X so we have to understand a little about network framework.

**reference**   
[How accelerometers work?](http://www.explainthatstuff.com/accelerometers.html)   

_Chime_ is time scheduler verticle which works on [Vert.x](http://vertx.io/) event bus and provides:  
* scheduling with _cron-style_, _interval_, _union_ or _custom_ timers:  
	* at a certain time of day (to the second)  
	* on certain days of the week, month or year  
	* with a given time interval  
	* with nearly any combination of all of above  
	* repeating a given number of times  
	* repeating until a given time / date  
	* repeating infinitely  
* proxying event bus with conventional interfaces  
* applying time zones available on _JVM_  
* flexible timers management system:  
	* grouping timers  
	* defining a timer start or end time  
	* pausing / resuming  
	* fire counting  
* listening and sending messages via event bus with _JSON_
* _publishing_ or _sending_ timer fire event to the address of your choice  

_Chime_ is written in [Ceylon](https://ceylon-lang.org) and is available at
[Ceylon Herd](https://herd.ceylon-lang.org/modules/herd.schedule.chime)  


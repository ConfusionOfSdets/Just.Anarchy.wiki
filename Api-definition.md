POST /anarchy/schedule/<anarchytype>           #creates schedule for type
PUT /anarchy/schedule/<anarchytype>            #updates schedule for type if not running
GET /anarchy/schedules/<anarchytype>           #individual schedule for type
GET /anarchy/schedules                         #all schedules 


GET /anarchy/triggers/<anarchytype>             #get triggers for type
GET /anarchy/triggers/                          #get all triggers for all types      
POST /anarchy/trigger/<anarchytype>/now         #run single instance of anarchy action (scheduled only types allowed)      
POST /anarchy/trigger/<anarchytype>/onrequest   #always run this anarchy action on every request 

GET /anarchy/abort                              #stop everything please
GET /anarchy/docs                               #swagger
Define 'leave time' in config using cron expression - "0 8 * * MON-FRI" - This enables smartMode. Use Later.js to modify nextBuses value to Yes/No depending on time of day.

* Assumes 30 minute ramp up to leave time, 60 minutes ramp down (90 minutes @ 10 points/call = 180 points)
* Assumes rest of day (450 minutes & 900 minutes @ 1 point/call = 270 points)
* Assumes total cost per day of SINGLE bus stop would be 450 points. Should allow for 2 smart stops, or 1 smart stop and 1 fixed stop

Other option is to define active window - say between 07:30 and 18:00 and turn off the module outside these times. 

Best option would be to combine both ideas - specify time when most accurate/detailed info is required ('leaveTime') **and** when to show the module - 06:30 - 10:00 Daily

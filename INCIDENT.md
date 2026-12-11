\## Fault 1: Unsorted down devices



Symptom: The devices that were down were not displayed in alphabetical order.



Cause: The code did not sort the list of down devices.



Fix: I added sorted() in linkwatch.py to sort the list.



Prevent: Run the tests before committing changes.









\## Fault 2: Incorrect uptime calculation

x	

Symptom: The uptime was 133.3% instead of 75%.



Cause: The number of active devices and the total number of devices were passed in the wrong order.



Fix: I corrected the order of the arguments in linkwatch.py.



Prevent: Run tests to check that the uptime percentage is calculated correctly.


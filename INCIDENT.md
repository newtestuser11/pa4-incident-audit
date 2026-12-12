\## Fault 1: Unsorted down devices



Symptom: The devices that were down were not displayed in alphabetical order.



Cause: The code did not sort the list of down devices.



Fix: I added sorted() in linkwatch.py to sort the list.



Prevent: Run the tests before committing changes.









\## Fault 2: Incorrect uptime calculation



Symptom: The uptime was 133.3% instead of 75%.



Cause: The number of active devices and the total number of devices were passed in the wrong order.



Fix: I corrected the order of the arguments in linkwatch.py.



Prevent: Run tests to check that the uptime percentage is calculated correctly.









\## Fault 3: Incorrect Docker Compose port format



Symptom: The port mapping was written as a single string.



Cause: Docker Compose requires the ports to be written as a list.



Fix: I changed the port mapping to a list in compose.yaml.



Prevent: Use docker compose config to check the configuration before deployment.











\## Fault 4: Incorrect SEED argument order



Symptom: The SEED value was used before it was defined.



Cause: The LABEL instruction was placed before the ARG instruction.



Fix: I moved ARG SEED=11 above the LABEL instruction in the Dockerfile.



Prevent: Check that build arguments are defined before they are used.









\## Fault 5: Jenkins ignores failed tests



Symptom: The pipeline could report success even when tests failed.



Cause: The test command contained || true, which ignored test failures.



Fix: I removed || true from the test command in Jenkinsfile.



Prevent: Check that the pipeline fails when a test fails.













\## Fault 6: Missing checkout step



Symptom: The GitHub Actions test job could not access the repository files.



Cause: The checkout step was missing from the test job.



Fix: I added actions/checkout@v5 to the test job in ci.yml.



Prevent: Check that each job downloads the required repository files before running tests.













\## Fault 7: Incorrect Ansible file path



Symptom: Ansible could start the service repeatedly.



Cause: The creates parameter checked the wrong file location.



Fix: I changed the creates path in ansible/site.yml.



Prevent: Make sure the creates path matches the actual output file location.













\## Fault 8: Incorrect Jenkins stage order



Symptom: The pipeline was configured to build the Docker image before running the tests.



Cause: The Build image stage was placed before the Test stage.



Fix: I moved the Test stage before the Build image stage in Jenkinsfile.



Prevent: Make sure tests pass before building the Docker image.









\## Optional



R1: The Nagios configuration checked for seed 18 instead of 11.



Fix: I corrected the seed value to 11 and fixed the quotation marks in optional/bytown.cfg.











R2: Entry 65 used single quotation marks instead of double quotation marks.



Fix: I replaced the single quotation marks with double quotation marks in optional/events.ndjson to make the JSON valid.





&#x09;


The Buildfile named `.cino.yml` is a file used by Continuous Ino to run the builds and tests. This file uses the YAML format for ease of use.

This is an example:
```yaml
main: ./src/sketch.ino 
baud: 9600 # optional
tests:
  - name: dummy-1
    file: ./tests/test1.ino
    timeout: 60s # optional
```

`main`: the path to the main file for the Arduino. This will get deleted during test runs  
`baud`: the baud rate the USB Serial will run on  
`tests`: A collection of tests to run.   
 \ -- `name`: the name of the test  
 \ -- `file`: the file of the test, has to contain `setup()` and `loop()`   
 \ -- `timeout`: how long the test may run 
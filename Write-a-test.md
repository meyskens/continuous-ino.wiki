Tests are being done using a test framework of your chosing! We're using [our fork of ardionounit](https://github.com/meyskens/arduinounit). Each test file has to have the `loop()` and `setup()` as we replace the main file during run.

As most aren't made to run on a CI we require you to do a few things.

- `Serial.print("\a")` needs to be executed when the test file finishes
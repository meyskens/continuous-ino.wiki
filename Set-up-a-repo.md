Your projects structure should follow the following. It is quite simple and still allows freedom

```
/
 -- libraries/
 -- src/
    \-- main.ino
 -- test/
    \-- test.ino
```

The src file is meant for your production source code. At least one of the files hould have the `setup()` and the `loop()` for the Arduino to run. This file should be named under `main` in the `.cino.yml` file. As we have to leave it out for tests.

The tests folder is added for Continuous Ino and contains the test files. More on that under "buildfile"

Do you need external libraries? You can put those in `libraries/` as this folder will be used as the root for Arduino
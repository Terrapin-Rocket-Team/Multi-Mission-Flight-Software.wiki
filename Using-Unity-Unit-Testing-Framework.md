# Using Unity With PlatformIO

This won't be super in-depth because it's a fairly easy process.

First, make sure you are in the `native` environment. You can change environments by clicking on this button on the bottom and selecting the new environment from the top:

![image](https://github.com/user-attachments/assets/2ee5a207-c727-46b2-b086-e95c8056a043)

## Writing a new suite of tests

1. Make a new folder undr the 'test' folder with the "test_" prefix and the name of the tests you are writing.

![image](https://github.com/user-attachments/assets/6b68b323-d361-4028-91ea-1ac19e0626ac)

2. Copy the contents of the `boilerplate.txt` file and paste them into a new file in that folder. This will become the `main` file of the unit test.

3. Edit the various sections of the file to build out the tests and supporting materials you need:

![image](https://github.com/user-attachments/assets/ad31c216-ed29-49c3-856e-915e15803a47)

Add the headers you need

![image](https://github.com/user-attachments/assets/ee3bfc69-04c1-4a97-bfbf-f2019c817eaf)

Add whatever global variables you might need

![image](https://github.com/user-attachments/assets/4a5274a5-d77f-409d-925a-bfbd12fbf525)

Write some number of individual unit tests. In this case, test that the copy constructor for `Matrix` indeed properly copies one matrix object to a new one. IntelliSense should help outline which asserts Unity comes pre-built with. Note that you may want to use TEST_ASSERT_EQUAL_FLOAT to help mitigate floating point precision errors.

![image](https://github.com/user-attachments/assets/7e25ab13-deb2-4f7f-a1ee-41a11dc72aaa)

Add some setup or cleanup functionality before each test, if you need to. Otherwise leave these functions empty (but do not delete them).

![image](https://github.com/user-attachments/assets/d016ea6c-dfc1-4121-b335-b7e8cab122ce)

Edit the main function to call each test. Notice the lack of `()` after each test method name.

## Running the tests

1. Again, ensure you are in the `native` environment.

2. Use the CLI or the UI to initiate the tests. For the UI, it's a small Erlenmeyer flask icon in the bottom row. To use the CLI, click the Terminal Icon on the bottom toolbar (note that this terminal is different from the standard ones as it temporarily adds pio to the PATH so you can call `pio` commands

Here are some of the CLI commands you can use:

- `pio test -e native`: This runs all tests. Leaving out the `-e` (environment) flag will cause it to error currently as the tests themselves do not properly build for Arduino.
- `pio test -e native -f "test_folder_name"`: Run a specific test instead of the entire gauntlet of them using the `-f` (filter) flag.
- `pio test -h`: Get help with the test command

## Note:

By default, the tests do not output console prints. To enable this, add a `-v` (verbose) flag to the command:

![image](https://github.com/user-attachments/assets/58ac6635-2e15-4d07-b48c-e2d46c11af70)

A basic test with no verbose flag where all tests pass.

![image](https://github.com/user-attachments/assets/fc44cb58-58ab-43dc-b4f1-f227c8cdf925)

With the verbose flag enabled. Notice the `1 2 3 4` set of numbers representing a `Matrix::disp()` method call in the first test:

![image](https://github.com/user-attachments/assets/0e7242cd-1029-426f-a173-34f5f47b7d9e)

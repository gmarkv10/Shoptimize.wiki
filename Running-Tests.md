Prerequisites for running the tests:
- Android Studio installed.
- Robotium installed as external library. 

Running All Tests
	In order to run testing suites for Shoptimize, ensure that Android Studio has correctly installed. Next, install Robotium as an external library for the project if it has not been installed already (it should come with the git repository.) Once both of these prerequisites have been met, perform the following steps to run the tests:

1. Open the Shoptimize project in Android Studio.
2. On the toolbar, click “Run.”
3. From the “Run” dropdown menu, click “Edit Configurations...”
4. A “Run/Debug Configurations” window should open. In the top-left corner of this window, there is a green plus sign. Click it and select “Android tests” from the dropdown menu that appears.
5. A new configuration should have been created. Name it something descriptive.
6. Navigate to the “General” tab of the configuration.
7. Set the “Test” radio button to “All in Package”
8. Select "app" from the "Module" dropdown menu.
9. In the “Package” text field, enter “com.cs320.shoptimize.shoptimizeapp”
10. In the “Specific instrumentation runner” text field, enter “android.test.InstrumentationTestRunner”
11. Adjust the other settings to your own desired preferences.
12. There is now a configuration for running all of the test suites for Shoptimize!

Running Individual Tests
	The process for running individual test suites is fairly similar to the process for running all test suites at once. Again, you'll need Robotium:

1. Open the Shoptimize project in Android Studio.
2. On the toolbar, click “Run”
3. From the “Run” dropdown menu, click “Edit Configurations...”
4. A “Run/Debug Configurations” window should open. In the top-left corner of this window, there is a green plus sign. Click it and select “Android tests” from the dropdown menu that appears.
5. A new configuration should have been created. Name it something descriptive.
6. Navigate to the “General” tab of the configuration.
7. Set the “Test” radio button to “Class”
8. Select "app" from the "Module" dropdown menu.
9. In the “Class” text field, enter the full name of the test class (this includes the package name) that you want to run.
10. In the “Specific instrumentation runner” text field, enter “android.test.InstrumentationTestRunner”
11. Adjust the other settings to your own desired preferences.
12. There is now a configuration for running all of the test suites for Shoptimize!
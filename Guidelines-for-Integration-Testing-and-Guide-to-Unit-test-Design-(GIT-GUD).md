
## Test Driven Development (TDD) ##

Tools used to develop automation testing in this project include Selenium and Junit.  Tests with the @test annotation and without the @ignore annotation are executed by Maven to determine whether the project is at a deployment-ready state.  In order to insure that only verified code is deployed, test methods are being written concurrently with the development of the functionality being tested. Developers who finish work on a use case should report their RTI to a tester so that the relevant unit test can be activated.  Testers should likewise proactively monitor completion of the use cases related to unit tests they've designed, to enable required unit tests as needed.

### Front-end unit test design ###

Tests should be extremely modular in order to improve readability.  WebElements involved in the test should be assigned using getter methods, and not hard-coded into the test method itself.  The following is a best-practices example that describes the structure (but not necessarily the naming conventions) of unit tests.

Contents of a test file and method that tests attendance, before completion of the feature:


    @test
    @ignore
    public static testTrainerSeesEverybodysAttendance(){
        //either use BeforeTest methods to log in and navigate to the attendance calendar
        //or insert a method here that can navigate to the attendance calendar
    
        String[] inputNames = getTSEA_inputNames();  //inputs for the test case, possibly hard-coded or found in a properties file
        LocalDate[] inputDates = getTSEA_inputDates(); //or even dynamic based on date of access
        String[] outputs = getTSEA_Outputs(); //outputs for the test case, similar
    
    
        setupTSEA_Data(); //Creates test data in the DB, if necessary

        for(int i = 0; i<inputs.length; i++){
            assertEquals(output[i], getAttendanceRecord(inputNames[i], inputDates[i]));
        }

        cleanupTSEA_Data(); //removes test records from the DB, if necessary

    }

    private static String getAttendanceRecord(String name, LocalDate day){
        return seleniumDriver.FindElement(null).getText();  
        //Before front end is created, logic for locating a WebElement isn't known.
        //The tester must replace 'null' with the correct logic once the developer finishes the page.
        //Once this is complete, the @ignore annotation may be removed, and the unit test will be active.
    }
    
    

Everything besides the WebElement accessor methods should be possible to design ahead of time.  Input and output logic, test setup methods, and test cleanup methods should be created as completely as possible, in order to ensure that completion of the test methods can happen as quickly as possible, enabling TDD and immediate feedback to the front-end developers.

### Back End and Integration Test Design ###

Back-end tests can be designed using knowledge of the controllers and the ERD, and will be used as part of front-end unit tests when necessary.  Integration tests can be developed to perform regression testing after entire use cases have been implemented.


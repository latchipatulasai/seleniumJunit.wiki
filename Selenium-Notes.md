SELENIUM

Application

An application is a software program that's designed to perform a specific function directly for the user or, in some cases, for another application program

Forms of Application

Mobile App

Desktop App

Web App → We will be focusing on automation functional testing of web Apps.

Services

I

SDLC

Planning - Requirement Gathering & analysis - Development - Testing - Deployment

Testing

Testing has 2 types, functional and non-functional, and can be done in manual and automated ways.

Here, as part of course, we will be focusing on automated functional testing.

What is Selenium

Open-source automation functional testing tool.
We can test web applications and iOS mobile applications(By adding some framework and files)

Why are we using selenium over other tools?

Open source

It supports 10 languages like JAVA, Ruby, PHP, C#, Python etc.

Cross browsing testing (Chrome, IE, FireFox)

Reduces the workload and time by enabling Cl and CT.

Types of Selenium

1. Selenium IDE

New to selenium

It has record and playback functionality (Reusability of code)

If the project is not complex, then you can use it.

If you need the scripts to be created quickly.

Cross browser testing is not required.

Generally, we are using it as prototyping tool.

2. Selenium WebDriver

Explained below.

3. Selenium Grid

We can run multiple test in parallel on multiple machines

Reduces the execution time
4. Selenium RC

Where the testing is handling by remote control.

Selenium WebDriver

It is API based solution and it is a set of libraries for automation.

Cross browsing test can be performed.

Complex functionalities

We can make use of 10 languages for preparing testing scripts

It can be used to automate any browser actions with drivers.

It can be used to interact with almost all the web elements.

Test script maintenance is easy.

Frameworks Used for Selenium WebDriver:

In different languages, you have different Frameworks available to implement Selenium WebDriver, for example NUnit in C#, PyUnit in Python etc.

Here we will be working with JAVA, so frameworks used are:

1. JUnit (Unit testing frameworks)

2. TestNG
JUNIT Framework:

Junit is a unit testing framework.

Styles

Heading 1

Select

Editing

Voice

Editor

A

It's providing some annotations. Description is mentioned below:

1. @Test: This annotation is telling the Junit framework is the method under this will be considered as actual test method, which

will test the functionality of the application. 2. @BeforeClass: This annotation is telling the Junit framework is the method under this will be considered as setup method, which will be used to set the preconditions required for testing the actual functionality of the application.

Method under this annotation will be executed before all test methods present in the class.

3. @Afterclass:: This annotation is telling the Junit framework is the method under this will be considered as tearDown method, which will be used to set the postconditions or releasing the preconditions required for testing the actual functionality of the application.

. Method under this annotation will be executed after all test methods present in the class.

4. @Before: This annotation is telling the Junit framework is the method under this will be considered as setup method, which will be used to set the preconditions required for testing the actual functionality of the application.

Method under this annotation will be executed before each test methods present in the class.

5. @After: This annotation is telling the Junit framework is the method under this will be considered as tearDown method, which will be used to set the postconditions or releasing the preconditions required for testing the actual functionality of the application.

Method under this annotation will be executed after each test methods present in the class.

Order of execution of test method -> It will be random.

If one test method is there → BC->B->Test1->A->AC

If two or more test methods are there BC->B->Test1->A-
>B->Test2->A->AC or BC->B->Test2->A->B->Test1->A->AC

WebDriver Interface

It is an interface provided by selenium which have some properties to perform browser actions.

WebDriver Interface Methods→

get("")→ Opens the URL of AUT

navigate()

close() Closes the current tab in browser.

quit()→ Closes all the tabs opened in the browser.

getTitle()→ returns title of the current web page

getCurrentUrl()→ returns url of the current web page

getPageSource()→ It will get the page source of the current page.

I

findElement() finds the element on the web page

for stopping the execution for some time you can make use of Thread.sleep() method.

Locators →

Locators are the identifiers which identify or locate the web elements uniquely on the web page.

ID→ It is unique for every WebElement.

Name → It is unique for a particular type of element.

LinkText→ This is used for purely locating anchor elements. It looks for exact match.
PartialLink Text→ This is used for purely locating anchor elements. It looks for partial match.

className This locator is used to locate the element on the web page for which the attribute class is available.

tagName Tag Name locator is used to find the elements matching the specified Tag Name. It is very helpful when we

extract the content within a Tag.

cssSelector → This is done by combination of attributes

➤TagName and ID→ TagName#ValueOfID

Example: driver.findElement(By.cssSelector("input#body_txtUserID"))

➤TagName and ClassName TagName.classname

Example: driver.findElement(By.cssSelector("input.buttonStyle"))

TagName and Any attribute → TagName[attribute valueOfAttribute]

Example: driver.findElement(By.cssSelector("input[type=password)"))

➤TagName, class and attribute → TagName.class[attribute valueOfAttribute]

Example: driver.findElement(By.cssSelector("input.buttonStyle[value=Login]"))

XPath → This is like a path of a given element from a root tag.

➤ Absolute(Full Xpath) → This won't be change-Fixed

➤ Relative → This will change person by person

➤ Custom This will change person by person,

WebElement →

1. Input Boxes (Text box) → sendkeys()

2. Anchor Elements (Links) → click()

3. Button click()
4. Drop downs → Using object of Select class →

selectByIndex(1)

selectByValue("1")

selectByVisible Text("Credit Card")

5. Check box → click()

6. Radio button → click()

7. Input file sendKeys(image path)

8. Text Message → getText()

9. WebTable → It is a webElement in HTML page embedded with table tag. (driver.findelement())

Rows tr tag. (table.findelements())

➤ Headers th tag. (table.findelements())

➤ Data td tag. (row.findelements())

10. Frame It is a WebElement in HTML page embedded with frame tag.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/FrameExample.html

11. MouseHover → It is a WebElement. To access it we need to hover over it.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/MouseHover.html

Object of Actions class is required.

12. Draggable and Droppable WebElements → These elements are handled by Actions class.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/Drag'N'Drop.html

13. Dynamic Web elements

PopUps → It is a new window open to give some information or to get the confirmation.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/PopupBox.html

Alert → It will have only one option. (accept())

Confirmation → Here we have two options. (accept(), dismiss())

Prompt → Here we have to enter some text value and accept or reject it. (sendKeys(), accept(), dismiss())

WebElement Interface →

➤ Each WebElement in a HTML page is represented in Selenium by using WebElement Interface.

➤ The WebElement are identified by using a class called By().

WebElements Methods→
http://10.82.181.42/Automation/DemoApps-Playgroundversion/MouseHover.html

Object of Actions class is required.

12. Draggable and Droppable WebElements → These elements are handled by Actions class.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/Drag'N'Drop.html

13. Dynamic Web elements

PopUps → It is a new window open to give some information or to get the confirmation.

http://10.82.181.42/Automation/DemoApps-Playgroundversion/PopupBox.html

Alert → It will have only one option. (accept())

Confirmation → Here we have two options. (accept(), dismiss())

Prompt → Here we have to enter some text value and accept or reject it. (sendKeys(), accept(), dismiss())

WebElement Interface →

➤ Each WebElement in a HTML page is represented in Selenium by using WebElement Interface.

➤ The WebElement are identified by using a class called By().

WebElements Methods→WebElements Methods->

Methods

clear()

click()

IsDisplayed()

IsEnabled()

isSelected()

submit()

getText()

get TagName()

getCssValue()

getSize()

getLocation()

I

Wait strategies →

1. Implicit wait

Clicks on any element.

Checks whether an element is currently displayed or not and returns a boolean true or false,

Checks whether an element is currently enabled or not and returns a boolean true or false,

Checks whether an item in checkbox, drop down list or radio button element is selected or not and returns a Boolean true or false.

This method works better than the click() if the element is a form is a form or the element to be clicked is within a form.

Fetches the visible text of an element. I.e. Innertext.

Fetches the tag name of the element.

Fetches the css property value of the given element.

Fetches the width and height of an element.

Fetches the element's x and y coordinates from the application screen.

You can make the execution wait for maximum fixed time if any exception occurs during execution.

Suppose we give implicit wait of 10 seconds and element is loaded on the page within 2 seconds, it will ignore remaining 10 seconds. That's why it known as dynamic wait.

Wait strategies →

1. Implicit wait

Editor

You can make the execution wait for maximum fixed time if any exception occurs during execution.

Suppose we give implicit wait of 10 seconds and element is loaded on the page within 2 seconds, it will ignore remaining 10 seconds. That's why it known as dynamic wait.

It is applicable globally means for all the web elements.

It's not applicable for dropdowns and dynamic web elements

2. Explicit wait

This strategy is handled by WebDriverWait class.

You can make the execution wait for maximum fixed time if any exception occurs during execution.

It is application on the particular element only.

Assertions

Assertion is a criteria to decide whether a test is passed or not. It is handled by Assert class.

1. Hard Assert

Controlled by Assert class.

It will stop the execution wherever test case failed.

It is available in Junit and TestNG both frameworks.

AaBbCcDc

AaBbCcDc

AaBbC

1 Normal

1 No Spac

Heading 1

Styles

2. Soft Assert

Controlled by object of SoftAssert class.

It will not stop the execution until the execution of assertAll() method.

It is available TestNG only.

Assertion Methods

1. assertEqual(expMsg, actMsg) → It will check for exact match in both the strings

2. assertTrue(condition) → If condition is true then it will say true else false

3. assertFalse(condition) → If condition is false then it will say true else false

4. assertNotNull(variable)

5. assertNull(variable)

Window Handling

When multiple windows are open, to switch to the required window.

getWindowHandles() method is used for getting the control over all the tabs(windows).

Parameterization:

Paragraph

Styles

Editing

Voice

A technique of providing one or more data to test method.

1. Excel parameterization →

It's a technique to read(Input) and write(Output) the data from excel.

To access this, we are making use of POI jars (Apache POI is a popular API that allows programmers to create, modify, and

display MS Office files using Java programs).

.xls and .xlsx

• FileInputStream → For reading the data from excel

FileOutputStream → For writing the data in excel

We will discuss .xslx file in our syllabus.

➤Workbook → XSSFWorkbook

➤ Sheet XSSFSheet

➤ Row XSSFRow

➤ Cell XSSFCell

➤ workbook.write(fos);

➤ fos.close();

➤ fis.close();
Screenshot:

TakesScreenshot ts = (TakesScreenshot) driver;

File source = ts.getScreenshotAs (OutputType.FILE);

// Allowing the driver to take screenshot

//It Will take the screenshot as FILE output

File destination = new File("C:\\Users\\pradeep.sen\\Music\\SeleniumResources_ScG\\Screenshot\\User.PNG");

FileUtils.copyFile(source, destination);

Junit Suite:

To run multiple Junit classes in the desired order.

@RunWith(Suite.class)

//To run suite class

@SuiteClasses (FramesDemo.class, Screenshot.class, PopUpsDemo.class)) //Putting multiple classes into desired order to execute

public class JUnit TestSuite {}

//The class will be considered as suite class

TestNG Framework

TestNg Framework → It is an extended version of Junit Framework with some advanced features.

Features:

1. To produce reports.

2. Advanced annotations
. Order of execution can be controlled

4. Parameterization can also be done by inbuilt annotations

5. Parallel execution(Not there in the syllabus)

TestNG Annotaions:

Annotations

Description

@BeforeSuite

It will run before all tests inside the test suite.

@BeforeTest

It will run before any test method belonging to the classes inside the <test> tag is run.

@BeforeClass

It will be run before the first test method in the current class is invoked.

@BeforeMethod

It will be run before each test method.

@Test

Marks a class or a method as a part of the test.

@AfterMethod

It will be run after each test method.

@AfterClass

It will be run after all the test methods in the current class have been run,

@After Test

will be run after all the test methods belonging to the classes inside the <test> tag have run.

@AfterSuite

It will be run after all tests in this suite have run.

@Parameter

It is used to fetch simple parameters defined in the testng.xml file.

@Optional

It will take default value if no parameter is passed or the variable is not found in the testng.xml file.

@DataProvider

It is used to supply data to a test method. It must return an Object[m][n] where m is for the number of sets of data and n is for the number of parameters to be passed.
TestNG Attributes:

Editing

Editor

Add

To add more flexibility and customization to the execution flow of test methods, you have attributes of @Test annotation. Let us discuss few of those attributes.

Voice

Attributes

Description

dependsOnMethods

This command is used to execute a method based on its dependent method.

Priority

This command sets the priority of the test method. Lower priorities will be scheduled first.

Enabled

The vaj, can be true if you want the test method to get executed else false.

Groups

It is used to club several test methods under a common name.

dataProvider

TestNG dataProvider is used to provide data sets for test method parameterization.

Parameterization →

A technique of providing the data to test method.

Ways →

1. Data Provider → It is providing the data from object method (Array) to test method.

It is using @DataProvider annotation.

It is using dataProvider TestNG attribute.

2. Xml parameterization →

To perform cross browsing testing.

To pass parameters from xml file to test methods.

For example
<parameter name = "browser Poth" value = "D:\\IVS_FILES\\ChromeDriver111\\chromedriver.exe"></parameter>

parameter name " < url" value="http://10.82.180.36/Common/Login.aspx"></parameter>

Always run the xml file as TestNG suite to execute respective test class.

3. Excel parameterization →

Already discussed in Junit framework.
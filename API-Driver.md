package com.vz.DriverClass;

import java.io.IOException;
import java.lang.reflect.Method;
import java.net.URL;
import java.util.concurrent.TimeUnit;

import org.apache.log4j.Logger;
import org.openqa.selenium.Platform;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.remote.DesiredCapabilities;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.remote.SessionId;
import org.testng.ITestResult;
import org.testng.Reporter;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterSuite;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.BeforeSuite;

import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.ExtentTest;
import com.aventstack.extentreports.markuputils.ExtentColor;
import com.aventstack.extentreports.markuputils.MarkupHelper;
import com.aventstack.extentreports.reporter.ExtentHtmlReporter;
import com.aventstack.extentreports.reporter.configuration.ChartLocation;
import com.aventstack.extentreports.reporter.configuration.Theme;
import com.verizon.qe.traceability.TestLogger;
import com.vz.utilities.CucumberReporterClass;
//import com.vtaf.reporting.CUCUreporter;
//import com.vz.testcases.HomePageTests;
//import com.vz.utilities.ReusableFunctions;

import io.restassured.builder.RequestSpecBuilder;
import io.restassured.response.Response;
import io.restassured.specification.RequestSpecification;

public class APIDriver {

	final static Logger logger = Logger.getLogger(BaseDriver.class);
	CucumberReporterClass CUCUreporter = new CucumberReporterClass();

	public static WebDriver driver;

	public static ExtentHtmlReporter htmlReporter;
	public static ExtentReports extent;
	public static ExtentTest test;
	public static String testSpaceArgument_1 = "";
	public static String testCaseName = "";
	public static String testCaseId = "";

	@BeforeSuite
	public static void getRemoteDriver() {

		htmlReporter = new ExtentHtmlReporter(System.getProperty("user.dir") + "\\extentreports\\ExtentReport.html");
		htmlReporter.loadConfig(System.getProperty("user.dir") + "/extentreports.xml");
		extent = new ExtentReports();
		extent.attachReporter(htmlReporter);

		extent.setSystemInfo("Name", "Automation");
		extent.setSystemInfo("Environment", "UAT");
		extent.setSystemInfo("User Name", "Kranthi");

		htmlReporter.config().setDocumentTitle("Automation Execution Report");
		htmlReporter.config().setReportName("Regression report");
		htmlReporter.config().setTestViewChartLocation(ChartLocation.TOP);
		htmlReporter.config().setTheme(Theme.STANDARD);
	}

	@BeforeMethod
	public void createTest(Method method) {
		String testName = method.getName();
		test = extent.createTest(testName);
	}

	@AfterMethod
	public void getResult(ITestResult result) {
		String extent = result.getName();
		logger.info("Result is " + extent);

		try {
			System.out.println("Check this report");
			CUCUreporter.createLogFile(CUCUreporter.featurelist);
			CUCUreporter.generateReport();
		} catch (Exception e) {
			e.printStackTrace();
		}

		if (result.getStatus() == ITestResult.FAILURE) {
			test.fail(MarkupHelper.createLabel(extent + "Test Case Failed", ExtentColor.RED));
			test.fail(result.getThrowable());
		} else if (result.getStatus() == ITestResult.SUCCESS) {
			test.pass(MarkupHelper.createLabel(extent, ExtentColor.GREEN));

		} else {
			test.skip(MarkupHelper.createLabel(extent + "Test Case Skipped", ExtentColor.BLUE));
			test.skip(result.getThrowable());
		}

		/*
		 * Test Space Integration
		 */
		if (result.getStatus() == ITestResult.SUCCESS) {
			TestLogger.postUrl(testSpaceArgument_1, testCaseId, "PASSED", testCaseName);
		} else {
			TestLogger.postUrl(testSpaceArgument_1, testCaseId, "FAILED", testCaseName);
		}

	}

	public static void driverBase() {
		String remoteExecution = "No";
		if (remoteExecution.equalsIgnoreCase("Yes")) {
			try {
				DesiredCapabilities capabilities = DesiredCapabilities.internetExplorer();
				capabilities.setPlatform(Platform.WINDOWS);
				capabilities.setBrowserName("internet explorer");

				driver = new RemoteWebDriver(new URL("http://qe-selenium-hub.ebiz.verizon.com:5014/wd/hub"),
						capabilities);

				System.out.println("Checking.... ");
				driver.manage().timeouts().pageLoadTimeout(60, TimeUnit.SECONDS);
				driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);

				if (driver == null) {
					System.out.println("Driver not launched due to issue at node");
				} else {
					System.out.println("Driver is " + driver);
				}
				System.out.println("HUB Connected Successfully");

				GetGridNodeIPAddress(driver);
			} catch (Exception e) {
				e.printStackTrace();
			}
		} else {

		}
	}

	/**
	 * @throws InterruptedException
	 *             ****************************************************************************
	 * 
	 * 
	 * 
	 ******************************************************************************/
	@AfterSuite
	public void tearDown() throws InterruptedException {
		System.out.println("In After Suite method");

		extent.flush();
		// driver.quit();
	}

	public void reportLog(String message) {
		// test.log(Status.INFO, message);//For extentTest HTML report

		System.out.println(message);
		test.info(message);
		logger.info("Message: " + message);
		Reporter.log(message);

	}

	// Comment The code
	public static void GetGridNodeIPAddress(WebDriver driver) throws IOException {

		try {
			SessionId sessionId = ((RemoteWebDriver) driver).getSessionId();
			String sessionIDstring = sessionId.toString();
			// String sessionURL =
			// "http://10.203.31.165:4444/grid/api/testsession?session="+sessionId;
			String hubUrl = "http://10-118-247-25.ebiz.verizon.com:5015/wd/hub";
			String sessionURL = hubUrl.replace("wd/hub", "grid/api/testsession");
			String inputlist = "\"session\" : \"" + sessionIDstring + "\"";
			// Prepare svc url
			String strSvcUrl = sessionURL;
			Response resp = null;
			String strResp = null;
			String APIBody = "{" + inputlist + "}";
			// logger.info("input=" + APIBody);
			System.out.println("input=" + APIBody);
			// Building request using requestSpecBuilder
			RequestSpecBuilder builder = new RequestSpecBuilder();
			// Setting API's body
			builder.setBody(APIBody);
			// Setting content type as application/json or application/xml
			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();
			// Making post request with authentication, leave blank in case
			// there are no credentials- basic("","")
			// logger.info("Svc URL= " + strSvcUrl);
			System.out.println("Svc URL= " + strSvcUrl);
			// Call service
			// resp = given().spec(requestSpec).when().post(strSvcUrl);

			// Comment The code
			// resp = given().spec(requestSpec).auth().basic("TEST",
			// "test").when().post(strSvcUrl);
			strResp = resp.asString();
			String NodeIPAddress = strResp.split("//")[1].split("\"")[0];
			// logger.info("Selenium Grid Node IP Address : " + NodeIPAddress);
			System.out.println("Selenium Grid Node IP Address : " + NodeIPAddress);
		} catch (Exception e) {
			// logger.info("Failed to find Selenium Grid Node IP Address.");
			System.out.println("Failed to find Selenium Grid Node IP Address.");

		}
	}

}
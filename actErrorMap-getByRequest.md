package com.vz.CustomerActivation.NTLS.API;

import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertTrue;
import java.io.IOException;
import java.sql.ResultSet;
import java.sql.SQLException;
import org.json.JSONObject;
import org.json.simple.JSONArray;
import org.testng.Assert;
import org.testng.annotations.Test;
import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.PropertiesClass;

import io.restassured.response.Response;

public class ActErrorMapGetByRequest extends APIDriver {
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	TestCases testCase;

	// POST - actErrorMap/getByRequest
	@Test(priority = 2, description = "Verfying the actErrorMap_getByRequest")
	public void testPost_actErrorMap_getByRequest() throws SQLException, ClassNotFoundException, IOException {

		try {

			APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
			APIDriver.testCaseName = "TestCases.java";
			APIDriver.testCaseId = "TCEVG-503";

			String expectedAttribute;

			System.out.println(
					"*************************************************** Execution started :: actErrorMap_getByRequest  POST API ***************************************************");
			String postRequestUri = PropertiesClass
					.getProp_CustomerActivation("POSTRequest_actErrorMap_getByRequest_URL");
			System.out.println("Passing actErrorMap_getByRequest POST API Service URL : ");
			// Cucumber - Given
			CucumberReporterClass.createStep("Passing actErrorMap_getByRequest POST Request URL : ", "PASSED",
					"" + postRequestUri);
			String requestBody = PropertiesClass.getProp_CustomerActivation("POST_actErrorMap_getByRequest_JSONBody");
			System.out.println('\n' + "Passing the Request Body : " + '\n');
			// Cucumber - Given
			CucumberReporterClass.createStep("Passing aactErrorMap_create POST Request Body : ", "PASSED",
					"" + requestBody);
			Response response = new ServiceCalls().doPOst(postRequestUri, requestBody);

			if (response.getStatusCode() == 200) {

				System.out.println('\n' + "Getting the Response body as : " + '\n' + response.getBody().asString());
				String bodyAsString = response.getBody().asString();
				Assert.assertEquals(
						bodyAsString.contains(PropertiesClass.getProp_CustomerActivation(
								"response_Validation_actErrorMap_getByRequest")) /* Expected value */,
						true /* Actual Value */);
			} else {
				System.out.println("Expected HTTP Status Code for actErrorMap/create POST API is '200' but getting : "
						+ response.getStatusCode());
			}

		}

		catch (Exception e) {
			System.out.println("Test Case is getting failed: " + e.getMessage());
			CucumberReporterClass.createStep("Test Case is getting failed : ", "FAILED", "");
		}
		System.out.println(
				"****************************************************  Execution end of :: actErrorMap/create  POST API ******************************************************");

		// To publish the steps information in Cucumber Report
		testCase = new TestCases();
		testCase.createScenario(" actErrorMap/getByRequest ");
		testCase.createFeature(" POST API ");
	}

}

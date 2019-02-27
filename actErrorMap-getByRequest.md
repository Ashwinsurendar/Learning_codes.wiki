package com.vz.CustomerActivation.NTLS.API;

import java.io.IOException;
import java.sql.SQLException;

import org.testng.Assert;
import org.testng.ITestResult;
import org.testng.annotations.Test;

import com.verizon.qe.traceability.TestLogger;
import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.PropertiesClass;

import io.restassured.response.Response;

public class ActErrorMapGetByRequest extends APIDriver{
	
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	TestCases testCase;
	
	// POST - actErrorMap/getByRequest
		@Test(priority = 1, description = "Verfying the actErrorMap_getByRequest")
		public void testPost_actErrorMap_getByRequest() throws SQLException, ClassNotFoundException, IOException 
		{
			
			try 
			{
				
			APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapGetByRequest";
			APIDriver.testCaseName = "ActErrorMapGetByRequest.java";
			APIDriver.testCaseId = "TCEVG-503";
			 
			//String expectedAttribute;
			
			System.out.println("*************************************************** Execution started :: actErrorMap_getByRequest  POST API(GetByRequest) ***************************************************"+'\n');
			String postRequestUri = PropertiesClass.getProp_CustomerActivation("POSTRequest_actErrorMap_getByRequest_URL");
			System.out.println("Getting  actErrorMap/getByRequest POST API Service URL from .properties file : ");
			// Cucumber - Given
			CucumberReporterClass.createStep(" Getting  actErrorMap/getByRequest POST API Service URL from properties file ", "PASSED", "" +postRequestUri);
			String requestBody = PropertiesClass.getProp_CustomerActivation("POST_actErrorMap_getByRequest_JSONBody");
			System.out.println('\n'+"Getting the Request Body from .properties file : "+'\n');
			// Cucumber - Given
			CucumberReporterClass.createStep(" Getting the Request Body from .properties file ", "PASSED", "" +requestBody);
			Response response=ServiceCalls.doPOst(postRequestUri, requestBody);
			
			if (response.getStatusCode()==200) {
				
				System.out.println('\n'+"Getting the Response body from the Server as : "+'\n'+ response.getBody().asString()+'\n');
				CucumberReporterClass.createWhen(" Getting the Response body from the Server ", "PASSED", ""+ response.getBody().asString());
				String bodyAsString = response.getBody().asString();
				Assert.assertEquals(bodyAsString.contains(PropertiesClass.getProp_CustomerActivation("response_Validation_actErrorMap_getByRequest")) /*Expected value*/, true /*Actual Value*/);
				System.out.println("Validation is successful :: actErrorMap_getByRequest POST API Test case is Passed"+'\n');
				CucumberReporterClass.baseStep(" Validation is successful :: An entity has been fetched from Database","PASSED","");
				}
			else {
				System.out.println("Expected HTTP Status Code for actErrorMap/create POST API is '200' but getting the Actual code as : "+response.getStatusCode()+"-Test Case failed");
			}
				
			} 
			
			catch (Exception e) 
			{			
				System.out.println("Test Case is getting failed: " + e.getMessage());
				CucumberReporterClass.createStep(" Test Case is getting failed : ", "FAILED", "");
			}
			System.out.println("**************************************************** Execution ended :: actErrorMap_getByRequest  POST API Test Case ******************************************************"+'\n');
		
		// To publish the steps information in Cucumber Report
			testCase=new TestCases();
			testCase.createScenario(" actErrorMap/getByRequest ");
			testCase.createFeature(" POST API_GetbyRequest ");
			
			
		}
		

}
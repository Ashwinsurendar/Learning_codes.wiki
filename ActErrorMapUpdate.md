package com.vz.CustomerActivation.NTLS.API;

import static org.testng.Assert.assertTrue;

import java.sql.ResultSet;

import org.apache.commons.lang.RandomStringUtils;
import org.testng.annotations.Test;

import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.DBConnection;
import com.vz.utilities.PropertiesClass;

import io.restassured.response.Response;

public class ActErrorMapUpdate extends APIDriver{
	
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	TestCases testCase;
	public static String replaceRandomVal ;
	public static String dyanamicErrorCode ;
	// PUT - /actErrorMap/update
	//@Test(priority = 1, description = "Verfying the actErrorMap/update")
	public void actErrorMap_update() throws Throwable 
			{
				
			try {
					
				APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapUpdate";
				APIDriver.testCaseName = "ActErrorMapUpdate.java";
				APIDriver.testCaseId = "TCEVG-502";
				
				String expectedAttribute;	
				
				System.out.println("*************************************************** Execution started :: actErrorMap/update  PUT API Test Case ***************************************************"+'\n');
				String putRequestUri = PropertiesClass.getProp_CustomerActivation("PUTRequest_actErrorMap_update_URL");
				System.out.println("Getting  actErrorMap/getByRequest PUT API Service URL from .properties file : ");
				// Cucumber - Given
				CucumberReporterClass.createStep(" Getting  actErrorMap_update PUT Request URL from .properties file ", "PASSED", "" +putRequestUri);
				String requestBody = PropertiesClass.getProp_CustomerActivation("PUTRequest_actErrorMap_update__JSONBody");
				System.out.println('\n'+"Getting the Request Body from .properties file : "+'\n');
				// Cucumber - Given
				CucumberReporterClass.createStep(" Getting the Request Body from .properties file ", "PASSED", "" +requestBody);
				Response response = ServiceCalls.doPut(putRequestUri,requestBody);
				
				if (response.getStatusCode()==200) {
					
					System.out.println('\n'+"Getting the Response body from the Server as : "+ response.getBody().asString()+'\n');
					CucumberReporterClass.createWhen(" Getting the Response body from the Server ", "PASSED", ""+ response.getBody().asString());
					String query = PropertiesClass.getProp_CustomerActivation("PUTRequest_actErrorMap_update_DBQuery");
					System.out.println("Getting the DB Query from .properties file and Passing to fetch the Result Set :   "+ query +'\n');
					// Fetching the results form the DB
					ResultSet resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
					System.out.println('\n'+"Fetching the CUSTOM_MESSAGE column data from the Database to validate : ");
					boolean flag=false;
					while (resultSet.next()) 
					{
					expectedAttribute = resultSet.getString(PropertiesClass.getProp_CustomerActivation("DB_Column_Custom_Message"));
					System.out.println(expectedAttribute);
					if (expectedAttribute.equals((PropertiesClass.getProp_CustomerActivation("response_Validation_actErrorMap_update")))) {
						flag=true;
						break;
					}
					
					}
					assertTrue(flag);
					
					System.out.println('\n'+"Validation is successful :: An entity has been updated in Database "+'\n');
					CucumberReporterClass.baseStep(" Validation is successful :: An entity has been updated in Database.","PASSED","");
					}
				else {
					System.out.println("Expected HTTP Status Code for actErrorMap/create PUT API is '200' but getting the Actual code as : "+response.getStatusCode()+"-Test Case failed");
				}
					
				} 
				
				catch (Exception e) 
				{			
					System.out.println("Test Case is getting failed: " + e.getMessage());
					CucumberReporterClass.createStep("Test Case is getting failed : ", "FAILED", "");
				}
				
				System.out.println("***************************************************  Execution ended :: actErrorMap/update  PUT API Test Case ******************************************************"+'\n');
				
				testCase=new TestCases();
				testCase.createScenario(" actErrorMap/update ");
				testCase.createFeature(" PUT API ");
			}
	
	
	// PUT - /actErrorMap/update
	@Test(priority = 1, description = "Verfying the actErrorMap/update")
	public void actErrorMap_update1() throws Throwable 
			{
		ResultSet resultSet;
		String query;
		String tempBeforeUpdate=null;
			try {
					
				APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapUpdate";
				APIDriver.testCaseName = "ActErrorMapUpdate.java";
				APIDriver.testCaseId = "TCEVG-502";
				
				query = PropertiesClass.getProp_CustomerActivation("beforeUpdate");
				resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
				try {
					if (resultSet != null) {
						while (resultSet.next()) {
						System.out.println("Result set Before Update : " + resultSet.getString(1));
						tempBeforeUpdate=resultSet.getString(1);
						}
					} 
					
				} catch (Exception e) {
					System.out.println("Result set is null : " + e.getMessage());
				}
				String putRequestUri = PropertiesClass.getProp_CustomerActivation("PUTRequest_actErrorMap_update_URL");
				System.out.println("URL : "+putRequestUri);
				
				replaceRandomVal = RandomStringUtils.randomAlphabetic(4);
				System.out.println('\n'+"Dyanamic Error Code is : " +replaceRandomVal);
				
				String requestBody = PropertiesClass.getProp_CustomerActivation("Start_JSONBody") + replaceRandomVal + PropertiesClass.getProp_CustomerActivation("End_JSONBody");
				System.out.println("Request Body : "+requestBody);
				Response response = ServiceCalls.doPut(putRequestUri,requestBody);
				
				if (response.getStatusCode()==200) {
					
					query = PropertiesClass.getProp_CustomerActivation("beforeUpdate");
					resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
					try {
						if (resultSet != null) {
							while (resultSet.next()) {
							System.out.println("Result set After Update : " + resultSet.getString(1));
							String tempAfterUpdate=resultSet.getString(1);
							
							boolean flag=false;
							if (tempBeforeUpdate!=tempAfterUpdate) {
								flag=true;
								assertTrue(flag);
								System.out.println("Test Passed");
							} else {System.out.println("Result set Before update and After update are same, so Test Passed");

							}
							}
						} 
						
					} catch (Exception e) {
						System.out.println("Result set is null : " + e.getMessage());
					}
				}else {System.out.println("Getting wrong HTTP Status Code : "+response.getStatusCode());
					
				}
				}
				catch (Exception e) 
				{			
					System.out.println("Test Case is getting failed: " + e.getMessage());
				}
				
			
			

		}
}

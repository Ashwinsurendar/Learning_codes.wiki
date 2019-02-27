package com.vz.CustomerActivation.NTLS.API;

import static org.testng.Assert.assertTrue;
import java.io.IOException;
import java.sql.ResultSet;
import java.sql.SQLException;
//import java.util.Random;
import org.apache.commons.lang.RandomStringUtils;
import org.testng.annotations.Test;
import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.DBConnection;
import com.vz.utilities.PropertiesClass;


import io.restassured.response.Response;

public class ActErrorMapCreate extends APIDriver{
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	public static String replaceRandomVal ;
	public static String dyanamicErrorCode ;
	TestCases testCase;
	
	// POST - /actErrorMap/create
	@Test(priority = 1, description = "Verfying the actErrorMap/create")
	public void testPost_actErrorMap_create() throws SQLException, ClassNotFoundException, IOException 
	{
		
		try 
		{
			
		APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapCreate";
		APIDriver.testCaseName = "ActErrorMapCreate.java";
		APIDriver.testCaseId = "TCEVG-505";
		 
		String expectedAttribute;
		System.out.println("*************************************************** Execution started :: actErrorMap/create  POST API Test case ***************************************************"+'\n');
		String postRequestUri = PropertiesClass.getProp_CustomerActivation("POSTRequest_actErrorMap_create_URL");
		System.out.println("Getting  actErrorMap/create POST API Service URL from .properties file : ");
		CucumberReporterClass.createStep("Getting  actErrorMap/create POST API Service URL from properties file ", "PASSED", "" +postRequestUri);
		String requestBody = PropertiesClass.getProp_CustomerActivation("POST_actErrorMapCreate_JSONBody");
	
		replaceRandomVal = RandomStringUtils.randomNumeric(2);
		requestBody = requestBody.replace("12", replaceRandomVal);
		dyanamicErrorCode = "QAST00" + replaceRandomVal ; 
		System.out.println('\n'+"Dyanamic Error Code is : " +dyanamicErrorCode);
		
		System.out.println('\n'+"Getting the Request Body from .properties file : "+'\n');
		CucumberReporterClass.createStep("Getting the Request Body from .properties file ", "PASSED", "" +requestBody);
		Response response=ServiceCalls.doPOst(postRequestUri, requestBody);
		
		if (response.getStatusCode()==200) {
			
			System.out.println('\n'+"Getting the Response body from the Server :: "+response.getBody().asString()+'\n');
			CucumberReporterClass.createWhen(" Getting the Response body from the Server ", "PASSED", ""+ response.getBody().asString());
			String query = PropertiesClass.getProp_CustomerActivation("POST_actErrorMapCreate_DBQuery");
			ResultSet resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
			System.out.println('\n'+"Fetching the ERROR_CODE column data from the Database table and Printing : "+'\n');
			
			boolean flag=false;
			while (resultSet.next()) 
			{
			expectedAttribute = resultSet.getString(PropertiesClass.getProp_CustomerActivation("DB_Column_ErrorCode"));
			System.out.println(expectedAttribute);
			if (expectedAttribute.equals((dyanamicErrorCode))) {
				flag=true;
				break;
			}
			
			}
			assertTrue(flag);
			System.out.println('\n'+"Validation is successful :: An entity has been created in Database "+'\n');
			CucumberReporterClass.baseStep(" Validation is successful :: An entity has been created in Database.","PASSED","");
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
		System.out.println("****************************************************  Execution ended :: actErrorMap/create  POST API Test Case ******************************************************"+'\n');
	
	// To generate the steps information in Cucumber Report
		testCase=new TestCases();
		testCase.createScenario(" actErrorMap/create ");
		testCase.createFeature(" POST API ");
	}

	
}
package com.vz.CustomerActivation.NTLS.API;

import static org.testng.Assert.assertTrue;
import java.io.IOException;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Random;

import org.json.simple.JSONArray;
import org.testng.Assert;
import org.testng.annotations.Test;
import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.DBConnection;
import com.vz.utilities.PropertiesClass;

import io.restassured.response.Response;

public class TestCases extends APIDriver{
	
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	TestCases testCase;
	
	// POST - /actErrorMap/create
	@Test(priority = 1, description = "Verfying the actErrorMap/create")
	public void testPost_actErrorMap_create() throws SQLException, ClassNotFoundException, IOException 
	{
		
		try 
		{
			
		APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
		APIDriver.testCaseName = "TestCases.java";
		APIDriver.testCaseId = "TCEVG-505";
		 
		String expectedAttribute;
		
		System.out.println("*************************************************** Execution started :: actErrorMap/create  POST API Test case ***************************************************"+'\n');
		String postRequestUri = PropertiesClass.getProp_CustomerActivation("POSTRequest_actErrorMap_create_URL");
		System.out.println("Getting  actErrorMap/create POST API Service URL from .properties file : ");
		// Cucumber - Given
		CucumberReporterClass.createStep("Getting  actErrorMap/create POST API Service URL from properties file ", "PASSED", "" +postRequestUri);
		String requestBody = PropertiesClass.getProp_CustomerActivation("POST_actErrorMapCreate_JSONBody");
		System.out.println('\n'+"Getting the Request Body from .properties file : "+'\n');
		// Cucumber - Given
		CucumberReporterClass.createStep("Getting the Request Body from .properties file ", "PASSED", "" +requestBody);
		Response response=new ServiceCalls().doPOst(postRequestUri, requestBody);
		
		if (response.getStatusCode()==200) {
			
			System.out.println('\n'+"Getting the Response body from the Server :: "+response.getBody().asString()+'\n');
			CucumberReporterClass.createWhen(" Getting the Response body from the Server ", "PASSED", ""+ response.getBody().asString());
			String query = PropertiesClass.getProp_CustomerActivation("POST_actErrorMapCreate_DBQuery");
			System.out.println("Getting the DB Query from .properties file and Passing to fetch the Result Set :   "+ query +'\n');
			// Fetching the results form the DB
			ResultSet resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
			System.out.println('\n'+"Fetching the ERROR_CODE column data from the Database table and Printing : "+'\n');
			
			boolean flag=false;
			while (resultSet.next()) 
			{
			expectedAttribute = resultSet.getString(PropertiesClass.getProp_CustomerActivation("DB_Column_ErrorCode"));
			System.out.println(expectedAttribute);
			if (expectedAttribute.equals((PropertiesClass.getProp_CustomerActivation("DB_Column_ErrorCode_DataValidation")))) {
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
	
	// To publish the steps information in Cucumber Report
	testCase = new TestCases();
	testCase.createScenario(" actErrorMap/create ");
	testCase.createFeature(" POST API ");
	}
	
	// POST - actErrorMap/getByRequest
	@Test(priority = 2, description = "Verfying the actErrorMap_getByRequest")
	public void testPost_actErrorMap_getByRequest() throws SQLException, ClassNotFoundException, IOException 
	{
		
		try 
		{
			
		APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
		APIDriver.testCaseName = "TestCases.java";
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
		Response response=new ServiceCalls().doPOst(postRequestUri, requestBody);
		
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
	testCase = new TestCases();
	testCase.createScenario(" actErrorMap/getByRequest ");
	testCase.createFeature(" POST API_GetbyRequest ");
	}
	
	// PUT - /actErrorMap/update
	@Test(priority = 3, description = "Verfying the actErrorMap/update")
	public void actErrorMap_update() throws Throwable 
			{
				
				try {
					
					APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
					APIDriver.testCaseName = "TestCases.java";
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
					Response response = new ServiceCalls().doPut(putRequestUri,requestBody);
					
					if (response.getStatusCode()==200) {
						
						System.out.println('\n'+"Getting the Response body from the Server as : "+'\n'+ response.getBody().asString()+'\n');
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
					
					testCase = new TestCases();
					testCase.createScenario(" actErrorMap/update ");
					testCase.createFeature(" PUT API ");
				}
	
	// DELETE - /actErrorMap/actErrorMapId/{actErrorMapId}
	@Test(priority = 4, description = "Verfying the actErrorMap/actErrorMapId/{actErrorMapId}")
	public void actErrorMap_actErrorMapId_actErrorMapId() throws Throwable 
		{
			String actualAttribute;	
			String expectedAttribute=PropertiesClass.getProp_CustomerActivation("expectedAttribute");
			
		try {
				APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
				APIDriver.testCaseName = "TestCases.java";
				APIDriver.testCaseId = "TCEVG-504";
			
				System.out.println("*************************************************** Execution started :: actErrorMap/actErrorMapId/actErrorMapId  DELETE API Test case ***************************************************"+'\n');
				String query = PropertiesClass.getProp_CustomerActivation("DeleteRequest_DBQuery");
				System.out.println("Getting the DB Query from .properties file and Passing to fetch the Result Set :   "+ query +'\n');
				// Fetching the results form the DB
				ResultSet resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
				while (resultSet.next()) 
				{
					actualAttribute = resultSet.getString(PropertiesClass.getProp_CustomerActivation("DB_Column_ErrorMapId"));
					System.out.println(actualAttribute);
					if (actualAttribute.equals(expectedAttribute)) 
					{
						Response response =new ServiceCalls().doDelete(PropertiesClass.getProp_CustomerActivation("DELETERequest_actErrorMap_actErrorMapId_actErrorMapId_URL").replace("{ErrorMapId}", actualAttribute));
						
						if (response.getStatusCode()==200) 
						{
							System.out.println('\n'+"Getting the Response Code as "+response.getStatusCode()+" from the Server - Validation is successful ::actErrorMap/reset DELETE API Test case is Passed"+'\n');
							CucumberReporterClass.baseStep(" Getting the Response Code as : " + response.getStatusCode()+" from the Server - Validation is successful :: actErrorMap/reset DELETE API Test case is Passed", "PASSED", "");
						} else {
							System.out.println("Expected HTTP Status Code for actErrorMap/create POST API is '200' but getting the Actual code as : "+response.getStatusCode()+"-Test Case failed");
						}
					}
				
				}
				
			}
			catch (Exception e) 
			{			
					System.out.println("Test Case is getting failed: " + e.getMessage());
					CucumberReporterClass.createStep("Test Case is getting failed : ", "FAILED", "");
			}
				
				
				System.out.println("***************************************************  Execution ended :: actErrorMap/actErrorMapId/actErrorMapId  DELETE API Test Case ******************************************************"+'\n');
				
				testCase = new TestCases();
				testCase.createScenario(" actErrorMap/actErrorMapId/actErrorMapId ");
				testCase.createFeature(" DELETE API ");
		}
			
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	// GET - /actErrorMap/reset
	 //@Test(priority = 1, description = "Verifying the GET actErrorMap/reset")
	public void testGet_actErrorMap_reset() throws Throwable 
	{
		
		APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.TestCases";
		APIDriver.testCaseName = "TestCases.java";
		APIDriver.testCaseId = "TCEVG-505";
		
				
		try {
			
			System.out.println("*************************************************** Execution started :: actErrorMap/reset  GET API Test Case ***************************************************");
			String getRequestUri = PropertiesClass.getProp_CustomerActivation("GETRequest_URL");
			System.out.println("Passing Swagger actErrorMap_reset GET Request URL : ");
			// Cucumber - Given
			CucumberReporterClass.createStep('\n'+"Passing actErrorMap_reset GET Request URL : ", "PASSED", "" +getRequestUri);
			Response response = new ServiceCalls().doGet(getRequestUri);
			//System.out.println(response.getBody().asString());
			int statusCode = response.statusCode(); 
			System.out.println('\n'+"Validating Response code: Getting Response code as "+statusCode+" from the Response");
			// Cucumber - When
			CucumberReporterClass.createWhen("Getting Response Status code as : ", "PASSED", ""+ statusCode);

			if (statusCode==200) 
			{
				System.out.println("Response code has been displayed as "+statusCode+" in Swagger UI for GET Request, Validation is successful.actErrorMap/reset GET API Test case is Passed."+'\n');
				// Cucumber - Then
				CucumberReporterClass.baseStep(" Validation is successful - Response code has been displayed as "+statusCode+" in Swagger UI for GET Request", "PASSED", "");
			} 
			System.out.println("*************************************************** Execution end of  :: actErrorMap/reset  GET API Test Case ***************************************************");
			
			
			testCase = new TestCases();
			testCase.createScenario(" actErrorMap/reset ");
			testCase.createFeature(" GET API ");
		}
		
		catch (Exception e) 
		{			
			System.out.println("Test Case is getting failed: " + e.getMessage());
			CucumberReporterClass.createStep("Test Case is getting failed : ", "FAILED", "");
		}
	}
	
	
	
	
	
	
	
	
	// Cucumber - Feature
	public void createFeature(String function) 
	{
	//System.out.println("In feature on Homepage");
	if (CucumberReporterClass.elementlist.size() > 0)
	CucumberReporterClass.createFeature(function, CucumberReporterClass.elementlist);
	CucumberReporterClass.elementlist = new JSONArray();
	}
	
	// Cucumber - Scenario
	public boolean createScenario(String function) 
	{
	//System.out.println("In scenaro on Homepage");
	boolean statusFlag= CucumberReporterClass.createScenario(function, CucumberReporterClass.steplist);
	CucumberReporterClass.steplist = new JSONArray();

	return statusFlag;
	}
	

	
	
	
	
	
	
	public  String generateRandomNumber(String requiredChar, int length)
	{
		StringBuilder sb = new StringBuilder();
		Random random = new Random();
		for (int i = 0; i < length; i++) {
			sb.append(requiredChar.charAt(random.nextInt(requiredChar
					.length())));
		}

		return sb.toString();
	}
	//String jsonBody ="{\\r\\n\\\"customMessage\\\": \\\"Technical issue at Activation\\\",\\r\\n\\\"errorCategory\\\": \\\"NAUTILUS\\\",\\r\\n  \\\"errorCode\\\": \\\"+"QAST00"+generateRandomNumber("123567",2)+"\\\",\\r\\n  \\\"errorMapId\\\": 0,\\r\\n  \\\"errorPattern\\\": \\\"LMP Build failed\\\",\\r\\n  \\\"isEnabled\\\": 1,\\r\\n  \\\"owner\\\": \\\"NAUTILUS\\\",\\r\\n  \\\"resolutionActions\\\": \\\"Need to be investigated\\\"\\r\\n}";
	
}
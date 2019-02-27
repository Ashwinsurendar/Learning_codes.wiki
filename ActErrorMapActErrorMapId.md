package com.vz.CustomerActivation.NTLS.API;

import java.sql.ResultSet;

import org.json.simple.JSONArray;
import org.testng.annotations.Test;

import com.vz.DriverClass.APIDriver;
import com.vz.utilities.CucumberReporterClass;
import com.vz.utilities.DBConnection;
import com.vz.utilities.PropertiesClass;

import io.restassured.response.Response;

public class ActErrorMapActErrorMapId extends APIDriver{
	
	static CucumberReporterClass cucuReporter = new CucumberReporterClass();
	ActErrorMapActErrorMapId testCase;
	
	// DELETE - /actErrorMap/actErrorMapId/{actErrorMapId}
		@Test(priority = 1, description = "Verfying the actErrorMap/actErrorMapId/{actErrorMapId}")
		public void actErrorMap_actErrorMapId_actErrorMapId() throws Throwable 
			{
				String actualAttribute;	
				String expectedAttribute=PropertiesClass.getProp_CustomerActivation("expectedAttribute");
				
			try {
					APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapActErrorMapId";
					APIDriver.testCaseName = "ActErrorMapActErrorMapId.java";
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
							Response response =ServiceCalls.doDelete(PropertiesClass.getProp_CustomerActivation("DELETERequest_actErrorMap_actErrorMapId_actErrorMapId_URL").replace("{ErrorMapId}", actualAttribute));
							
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
					// To generate the steps information in Cucumber Report
					testCase=new ActErrorMapActErrorMapId();
					testCase.createScenario(" actErrorMap/actErrorMapId/actErrorMapId ");
					testCase.createFeature(" DELETE API ");
			}

		
		
		//@Test(priority = 1, description = "Verfying the actErrorMap/actErrorMapId/{actErrorMapId}")
		public void actErrorMap_actErrorMapId_actErrorMapId1() throws Throwable 
			{
			ResultSet resultSet;
			String query;
			String tempBeforeUpdate=null;
			
				String actualAttribute;	
				String expectedAttribute=PropertiesClass.getProp_CustomerActivation("expectedAttribute");
				
			try {
					APIDriver.testSpaceArgument_1 = "NTLS.API.iEN_ART2.CUSTOMER-ACTIVATION.ActErrorMapActErrorMapId";
					APIDriver.testCaseName = "ActErrorMapActErrorMapId.java";
					APIDriver.testCaseId = "TCEVG-504";
				
					resultSet = DBConnection.DBConnectionOpen_CustomerActivation("select * from NG_ACTIVATION.ACT_ERROR_MAP");
					
					try {
						if (resultSet != null) {
							while (resultSet.next()) {
							String mapId=resultSet.getString("ERROR_MAP_ID");
							//System.out.println("Error Map Ids : " + mapId);
							String firstVal=mapId.valueOf(1);
							System.out.println("first Val"+firstVal);
							}
							
						} 
						
					} catch (Exception e) {
						System.out.println("Result set is null : " + e.getMessage());
					}
					
					
					
					/*String query = PropertiesClass.getProp_CustomerActivation("DeleteRequest_DBQuery");
					ResultSet resultSet = DBConnection.DBConnectionOpen_CustomerActivation(query);
					while (resultSet.next()) 
					{
						actualAttribute = resultSet.getString(PropertiesClass.getProp_CustomerActivation("DB_Column_ErrorMapId"));
						if (actualAttribute.equals(expectedAttribute)) 
						{
							Response response =ServiceCalls.doDelete(PropertiesClass.getProp_CustomerActivation("DELETERequest_actErrorMap_actErrorMapId_actErrorMapId_URL").replace("{ErrorMapId}", actualAttribute));
							
							if (response.getStatusCode()==200) 
							{
								System.out.println('\n'+"Getting the Response Code as "+response.getStatusCode()+" from the Server - Validation is successful ::actErrorMap/reset DELETE API Test case is Passed"+'\n');
							} else {
								System.out.println("Expected HTTP Status Code for actErrorMap/create POST API is '200' but getting the Actual code as : "+response.getStatusCode()+"-Test Case failed");
							}
						}
					
					}*/
					
				}
				catch (Exception e) 
				{			
						System.out.println("Test Case is getting failed: " + e.getMessage());
				}
					
					
					System.out.println("***************************************************  Execution ended :: actErrorMap/actErrorMapId/actErrorMapId  DELETE API Test Case ******************************************************"+'\n');
			}























//Cucumber - Feature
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
	
}











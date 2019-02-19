package com.vz.CustomerActivation.NTLS.API;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

import com.vz.utilities.PropertiesClass;

public class DBConnection {
	public static boolean flag;
	public static ResultSet myResultSet;
	public static Connection myConnection;

	public static ResultSet DBConnectionOpen(String readRecordSQLQuary) throws SQLException, ClassNotFoundException {
		do {
			try {
				String dbURL = "jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=nts-nt4v-rds-ora-uat.csa9auzq3toz.us-east-1.rds.amazonaws.com)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=ORCL)))";
				String strUserID = "VIST";
				String strPassword = "zu$eHen5";
				Connection myConnection = DriverManager.getConnection(dbURL, strUserID, strPassword);

				Statement sqlStatement = myConnection.createStatement();
				String readRecordSQL = readRecordSQLQuary;
				myResultSet = sqlStatement.executeQuery(readRecordSQL);

				System.out.println("Inside DBConnection :: DBConnectionOpen");
				System.out.println("Connection Established"+'\n');

				flag = true;

			} catch (Exception e) {
				System.out.println(e);
				flag = false;
			}
		} while (flag == false);
		return myResultSet;
	}
	
	public static ResultSet DBConnectionOpen_CustomerActivation(String readRecordSQLQuary) throws SQLException, ClassNotFoundException {
		do {
			try {
				/*String dbURL = "jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=chatbotdev2.csa9auzq3toz.us-east-1.rds.amazonaws.com)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=ORCL)))";
				String strUserID = "NG_ACTIVATION_APP";
				String strPassword = "activation_Dev1";*/
				
				String dbURL = PropertiesClass.getProp_CustomerActivation("DB_URL");
				String strUserID = Encryption.decrypt(PropertiesClass.getProp_CustomerActivation("DB_UserName"));
				String strPassword = Encryption.decrypt(PropertiesClass.getProp_CustomerActivation("DB_Password"));
				
				Connection myConnection = DriverManager.getConnection(dbURL, strUserID, strPassword);
				// Object(sqlStatement) will send SQL Statements to the Data Base
				Statement sqlStatement = myConnection.createStatement();
				// Storing SQL Query 
				String readRecordSQL = readRecordSQLQuary;
				//Executes SQL Statement and returns ResultSet Object
				myResultSet = sqlStatement.executeQuery(readRecordSQL);

				System.out.println("Inside DBConnection :: DBConnectionOpen");
				System.out.println("Connection Established");
 
				
				flag = true;

			} catch (Exception e) {
				System.out.println(e);
				flag = false;
			}
		} while (flag == false);
		return myResultSet;
	}

	public static void DBConnectionClose() throws SQLException {
		myResultSet.close();
		myConnection.close();
		System.out.println("Connection Closed");
	}
}
package com.vz.utilities;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

public class PropertiesClass {
	
	public static String getProp(String field) throws IOException {

	Properties config = new Properties();
	
	FileInputStream fis = new FileInputStream(System.getProperty("user.dir")+ "\\src\\test\\resources\\properties\\ConfigurationFile.properties");

	config.load(fis);
	
	String propValue =config.getProperty(field);
	
	return propValue;
			
	}

	public static String getProp_CustomerActivation(String string) {
		// TODO Auto-generated method stub
		return null;
	}
}

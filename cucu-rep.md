package com.vz.utilities;

import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

import org.apache.commons.io.FilenameUtils;
import org.apache.log4j.Logger;
import org.apache.velocity.exception.VelocityException;
import org.json.simple.JSONArray;
import org.json.simple.JSONObject;

import net.masterthought.cucumber.ReportBuilder;

public class CucumberReporterClass {

	final static Logger logger = Logger.getLogger(CucumberReporterClass.class);
	public static boolean isHc = false;
	static Path cwd = Paths.get(".");
	public static final String Path_Common = cwd.toAbsolutePath().toString().substring(0,
			cwd.toAbsolutePath().toString().length() - 1);
	public static final String Path_Root = Path_Common.split("src")[0];

	public static JSONArray steplist = new JSONArray();
	public static JSONObject current_step = new JSONObject();
	public static String step_status = null;

	public static String step = "";

	public static JSONObject current_feature = null;
	public static JSONArray elementlist = new JSONArray();
	public static JSONArray featurelist = new JSONArray();
	public static JSONObject scenariobj = null;
	public static long start_time = System.nanoTime();
	public static long end_time = System.nanoTime();

	// //static final ExtentReports extent = ExtentReports.get(UIAM.class);

	public static void createStep(String Step1Name, String Step1resultTemp, String err_msg, double StepDuration) {

		String Step1result;
		if (Step1resultTemp.equalsIgnoreCase("PASSED")) {
			Step1result = "passed";
			if (Step1Name != null && !Step1Name.trim().isEmpty())
				Step1Name = Step1Name.toUpperCase() + " : " + err_msg;
			else
				Step1Name = err_msg;
		} else {
			Step1result = "failed";
			if (Step1Name == null || Step1Name.trim().isEmpty()) {
				Step1Name = "Error : ";
			}
		}
		JSONObject stepsObj = new JSONObject();
		JSONObject resultObj = new JSONObject();
		// /end_time = System.nanoTime();
		double difference = (end_time - start_time);
		resultObj.put("duration", difference);
		// resultObj.put("duration", StepDuration);
		resultObj.put("status", Step1result);

		if (err_msg != null || err_msg != "") {
			resultObj.put("message", err_msg);
		}
		stepsObj.put("result", resultObj);
		stepsObj.put("name", Step1Name);
		stepsObj.put("keyword", "Then");
		stepsObj.put("line", "4");
		JSONObject matchObj = new JSONObject();
		matchObj.put("location", "dummy6()");
		stepsObj.put("match", matchObj);
		steplist.add(stepsObj);
		start_time = System.nanoTime();
	}

	public static void createStep(String Step1Name, String Step1resultTemp, String err_msg) {
		String Step1result;
		if (Step1resultTemp.equalsIgnoreCase("PASSED")) {
			Step1result = "passed";
			if (Step1Name != null && !Step1Name.trim().isEmpty())
				Step1Name = Step1Name.toUpperCase() + " : " + err_msg;
			else
				Step1Name = err_msg;
			System.out.println(err_msg);
		} else {
			Step1result = "failed";
			if (Step1Name == null || Step1Name.trim().isEmpty()) {
				Step1Name = "Error : ";
			}
		}
		//
		JSONObject stepsObj = new JSONObject();
		JSONObject resultObj = new JSONObject();
		end_time = System.nanoTime();
		double difference = (end_time - start_time);
		resultObj.put("duration", difference);
		// resultObj.put("duration", StepDuration);
		resultObj.put("status", Step1result);

		if (err_msg != null || err_msg != "") {
			resultObj.put("message", err_msg);
		}
		stepsObj.put("result", resultObj);
		stepsObj.put("name", Step1Name);
		stepsObj.put("keyword", "Given");
		stepsObj.put("line", "4");
		JSONObject matchObj = new JSONObject();
		matchObj.put("location", "dummy6()");
		stepsObj.put("match", matchObj);
		steplist.add(stepsObj);
		start_time = System.nanoTime();
	}

	public static void baseStep(String Step1Name, String Step1resultTemp, String err_msg) {
		String Step1result;
		if (Step1resultTemp.equalsIgnoreCase("PASSED")) {
			Step1result = "passed";
			if (Step1Name != null && !Step1Name.trim().isEmpty())
				Step1Name = Step1Name + "  " + err_msg;
			else
				Step1Name = err_msg;
		} else {
			Step1result = "failed";
			if (Step1Name == null || Step1Name.trim().isEmpty()) {
				Step1Name = "Error : ";
			}
		}
		//
		JSONObject stepsObj = new JSONObject();
		JSONObject resultObj = new JSONObject();
		end_time = System.nanoTime();
		double difference = (end_time - start_time);
		resultObj.put("duration", difference);
		// resultObj.put("duration", StepDuration);
		resultObj.put("status", Step1result);

		if (err_msg != null || err_msg != "") {
			resultObj.put("message", err_msg);
		}
		stepsObj.put("result", resultObj);
		stepsObj.put("name", Step1Name);
		stepsObj.put("keyword", "Then");
		stepsObj.put("line", "4");
		JSONObject matchObj = new JSONObject();
		matchObj.put("location", "dummy6()");
		stepsObj.put("match", matchObj);
		steplist.add(stepsObj);
		start_time = System.nanoTime();
	}

	public static void createWhen(String Step1Name, String Step1resultTemp, String err_msg) {
		String Step1result;
		if (Step1resultTemp.equalsIgnoreCase("PASSED")) {
			Step1result = "passed";
			if (Step1Name != null && !Step1Name.trim().isEmpty())
				Step1Name = Step1Name + " : " + err_msg;
			else
				Step1Name = err_msg;
		} else {
			Step1result = "failed";
			if (Step1Name == null || Step1Name.trim().isEmpty()) {
				Step1Name = "Error : ";
			}
		}
		//
		JSONObject stepsObj = new JSONObject();
		JSONObject resultObj = new JSONObject();
		end_time = System.nanoTime();
		double difference = (end_time - start_time);
		resultObj.put("duration", difference);
		// resultObj.put("duration", StepDuration);
		resultObj.put("status", Step1result);

		if (err_msg != null || err_msg != "") {
			resultObj.put("messgae", err_msg);
		}
		stepsObj.put("result", resultObj);
		stepsObj.put("name", Step1Name);
		stepsObj.put("keyword", "When");
		stepsObj.put("line", "4");
		JSONObject matchObj = new JSONObject();
		matchObj.put("location", "dummy6()");
		stepsObj.put("match", matchObj);
		steplist.add(stepsObj);
		start_time = System.nanoTime();
	}

	public static boolean createScenario(String scenarioName, JSONArray stepsList) {
		JSONObject scenarioObj = new JSONObject();

		boolean passed = true;
		JSONObject stepsObj;
		JSONObject resultObj;

		scenarioObj.put("id", scenarioName);
		scenarioObj.put("description", "");
		scenarioObj.put("name", scenarioName);
		scenarioObj.put("keyword", "Scenario");
		scenarioObj.put("line", "3");
		scenarioObj.put("steps", stepsList);
		scenarioObj.put("type", "scenario");
		elementlist.add(scenarioObj);

		for (int i = 0; i < stepsList.size(); i++) {
			stepsObj = (JSONObject) stepsList.get(i);
			resultObj = (JSONObject) stepsObj.get("result");
			if (resultObj.get("status").toString().equalsIgnoreCase("failed")) {
				passed = false;
			}
		}
		return passed;

	}

	public static void createFeature(String featureName, JSONArray elementsList) {
		JSONObject featureObj = new JSONObject();
		featureObj.put("id", featureName);
		featureObj.put("description", "");
		featureObj.put("name", featureName);
		featureObj.put("keyword", "Feature");
		featureObj.put("line", "1");
		featureObj.put("elements", elementsList);
		featureObj.put("uri", featureName);
		featurelist.add(featureObj);
	}

	public static JSONArray createList(JSONObject... args) {
		JSONArray returnList = new JSONArray();
		for (JSONObject arg : args) {
			returnList.add(arg);
		}
		return returnList;
	}

	public static void createLogFile(JSONArray featureList) throws IOException {
		Date date = new Date();
		FileWriter file = new FileWriter("test.json");
		logger.info("Path_Root in createlog=" + Path_Root);
		file.write(featureList.toJSONString());
		file.flush();
		file.close();
	}

	public static void updateJSON() {

	}

	public static void generateReport() throws VelocityException, IOException {
		logger.info("Path_Common=" + Path_Common);
		logger.info("Path_Root=" + Path_Root);
		File reportOutputDirectory = new File("target");
		// File mainFolder = new File(Path_Root);
		File mainFolder = new File(".");
		List<String> list = new ArrayList<String>();
		list.addAll(getFiles(mainFolder));
		String pluginUrlPath = "";
		String buildNumber = "1";
		String buildProject;
		boolean skippedFails = true;
		boolean pendingFails = true;
		boolean undefinedFails = true;
		boolean missingFails = true;
		boolean flashCharts = true;
		boolean runWithJenkins = true;
		boolean artifactsEnabled = false;
		String artifactConfig = "";
		boolean highCharts = false;
		boolean parallelTesting = true;

		ReportBuilder reportBuilder = new ReportBuilder(list, reportOutputDirectory, pluginUrlPath, buildNumber,
				"cucumber-jvm", skippedFails, pendingFails, undefinedFails, missingFails, flashCharts, runWithJenkins,
				artifactsEnabled, artifactConfig, highCharts, parallelTesting);
		reportBuilder.generateReports();

	}

	public static List<String> getFiles(File f) {
		List<String> fileNames = new ArrayList<String>();
		File[] listOfFiles = f.listFiles();
		for (File file : listOfFiles) {
			if (file.isFile()) {
				String fileName = file.getName();
				if (FilenameUtils.isExtension(fileName, "json")) {
					fileNames.add(file.getAbsolutePath());
				}
			}
		}
		return fileNames;
	}

}// end of class

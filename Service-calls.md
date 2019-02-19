package com.vz.CustomerActivation.NTLS.API;

import io.restassured.builder.RequestSpecBuilder;
import io.restassured.response.Response;
import io.restassured.specification.RequestSpecification;
import static io.restassured.RestAssured.given;

public class ServiceCalls {
	public Response doPOst(String serviceName, String inputJson) {

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(inputJson);
			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("IVAPP", "ivapp").when().post(serviceName);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doPOstHeader(String serviceName, String inputJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(inputJson);
			builder.addHeader("USERNAME", "harika");
			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().post(serviceName);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doPostWithUrlDecoding(String serviceName, String inputJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(inputJson);
			builder.setContentType("application/json; charset=UTF-8");
			builder.setUrlEncodingEnabled(false);
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().post(serviceName);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doPut(String serviceName, String inputJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(inputJson);

			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().put(serviceName);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doGet(String serviceName) {

		Response resp = null;

		try {
			resp = given().auth().basic("TEST", "test").when().get(serviceName);
			// System.out.println(resp.asString());
		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	/*
	 * public static Response doPut(String serviceName, String inputJson) { // TODO
	 * Auto-generated method stub Response resp = null; try { RequestSpecBuilder
	 * builder = new RequestSpecBuilder();
	 * 
	 * builder.setBody(inputJson);
	 * 
	 * builder.setContentType("application/json; charset=UTF-8");
	 * RequestSpecification requestSpec = builder.build();
	 * 
	 * resp = given() .spec(requestSpec) .auth()
	 * .basic(HandlePropertiesFile.getPropValue("WSERV_UID"),
	 * HandlePropertiesFile.getPropValue("WSERV_PASS")).when().put(serviceName);
	 * 
	 * } catch (Exception ex) { ex.printStackTrace(); }
	 * 
	 * return resp; }
	 */

	public Response doPatch(String serviceUrl, String putJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(putJson);

			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().patch(serviceUrl);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response delete(String serviceUrl) {

		Response resp = null;

		try {
			resp = given().auth().basic("TEST", "test").when().delete(serviceUrl);
			// System.out.println(resp.asString());
		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doDelete(String serviceUrl, String inputJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			// builder.setBody(inputJson);

			builder.setContentType("application/json; charset=UTF-8");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().delete(serviceUrl);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doPOstWithHeader(String serviceName, String inputJson) {
		// TODO Auto-generated method stub

		Response resp = null;
		try {
			RequestSpecBuilder builder = new RequestSpecBuilder();

			builder.setBody(inputJson);
			builder.setContentType("application/json; charset=UTF-8");
			builder.addHeader("USER_ID", "TEST");
			RequestSpecification requestSpec = builder.build();

			resp = given().spec(requestSpec).auth().basic("TEST", "test").when().post(serviceName);

		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doGetWithHeader(String serviceName) {

		Response resp = null;
		RequestSpecBuilder builder = new RequestSpecBuilder();
		builder.setContentType("application/json; charset=UTF-8");
		builder.addHeader("vzId", "SAMASR8");
		try {
			resp = given().auth().basic("TEST", "test").when().get(serviceName);
			// System.out.println(resp.asString());
		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}

	public Response doDelete(String serviceUrl) {
		// TODO Auto-generated method stub

		Response resp = null;

		try {
			resp = given().auth().basic("IVAPP", "ivapp").when().delete(serviceUrl);
			// System.out.println(resp.asString());
		} catch (Exception ex) {
			ex.printStackTrace();
		}

		return resp;
	}
}

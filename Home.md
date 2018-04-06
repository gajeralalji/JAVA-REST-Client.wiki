Welcome to the JAVA-REST-Client wiki!
# JAVA-REST-Client
Java Rest API buit for java developers to consume any type of REST webservices in their java based applications like spring, ADF, any java project. It is easy to use and most of the complexity of marshaling and unmarshalling handled by this client itself. 

# Usage:
* First according to your request and response create your JAVA POJO classes to store response in java and to send request in java object.
* Go to http://www.jsonschema2pojo.org/
* Copy and paste your service JSON response and Request if PUT or POST reuest used in above site.
* Give Package and Class name , Ex: if Generating classes for Response give parent classname like Response.java
* Select source type JSON Schema or JSON based on your data.
* Select annotation style as GSON.
* Download your java class zip and extract and use for consuming your REST services
* Import Gson-2.8.2.jar to your project

For Calling REST services use below code and update your Request and Response according to your services.

# 1) Calling Get Type of Service with JSON Object Response.

		RESTUtil restUtil = new RESTUtil();
		Map<String, String>  criteria = new HashMap<String, String>();
		//add your All Get parameters in below Map
		criteria.put("per_page", "3");
		criteria.put("Param_key", PARAM_VALUE);
		//pass criteria as null if Get request doesn't need any parameter.
		User user = restUtil.sendGetRestRequest(endPointURL, criteria, User.class);

# 2) Calling Get Type of Service with JsonArray Response.

		RESTUtil restUtil = new RESTUtil();
		Users users = new Users();
		List<User> userList = restUtil.sendGetRestJArrayRequest(endPointURL, null, 
		new TypeToken<List<User>>() {}.getType());

# 3) Calling Post Type of Service with Object Response.

	           AddressRequest addressRequest= new AddressRequest();
           addressRequest.setStreetName(streetName);
           addressRequest.setStreetNumber(streetNo);
           addressRequest.setDirection(dir);
           // Let's say you have address service which returns json response based on json request having streetNo, StreetName and Direction you can use this example to send post request by generating request class and response class from json request and response.
           RESTUtil restUtil= new RESTUtil();
           AddressResponse addressResponse= restUtil.sendPostRestRequest(fetchUrl, addressRequest, AddressResponse.class);


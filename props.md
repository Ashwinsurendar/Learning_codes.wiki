DB_URL=jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=chatbotdev2.csa9auzq3toz.us-east-1.rds.amazonaws.com)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=ORCL)))
DB_UserName=TkdfQUNUSVZBVElPTl9BUFA=
DB_Password=YWN0aXZhdGlvbl9EZXYx


# GET Request - actErrorMap/reset
GETRequest_URL=https://nautilus-services-qa.cfappsawsnpeast-hto.ebiz.verizon.com/xsnc-details/actErrorMap/reset

# POST Request -  actErrorMap_create
POSTRequest_actErrorMap_create_URL=https://nautilus-services-qa.cfappsawsnpeast-hto.ebiz.verizon.com/xsnc-details/actErrorMap/create
#CustomerActivation_Swagger_POST_actErrorMapCreate_JSONBody={\r\n\"customMessage\": \"Equipment issue\",\r\n\"errorCategory\": \"Error_SIT_001\",\r\n  \"errorCode\": \"CA_SIT_Ash_001\",\r\n  \"errorMapId\": 0,\r\n  \"errorPattern\": \"Failure Ash\",\r\n  \"isEnabled\": 1,\r\n  \"owner\": \"QA_Ash\",\r\n  \"resolutionActions\": \"string\"\r\n}
POST_actErrorMapCreate_JSONBody={\r\n\"customMessage\": \"Technical issue at Activation\",\r\n\"errorCategory\": \"NAUTILUS\",\r\n  \"errorCode\": \"QAST0014\",\r\n  \"errorMapId\": 0,\r\n  \"errorPattern\": \"LMP Build failed\",\r\n  \"isEnabled\": 1,\r\n  \"owner\": \"NAUTILUS\",\r\n  \"resolutionActions\": \"Need to be investigated\"\r\n}
POST_actErrorMapCreate_DBQuery=select * from NG_ACTIVATION.ACT_ERROR_MAP
DB_Column_ErrorCode=ERROR_CODE
DB_Column_ErrorCode_DataValidation=QAST0014

# POST Request -  actErrorMap_getByRequest
POSTRequest_actErrorMap_getByRequest_URL=https://nautilus-services-qa.cfappsawsnpeast-hto.ebiz.verizon.com/xsnc-details/actErrorMap/getByRequest
POST_actErrorMap_getByRequest_JSONBody={\r\n\"customMessage\": \"\",\r\n\"errorCategory\": \"\",\r\n  \"errorCode\": \"QAST0012\",\r\n  \"errorMapId\": \"\",\r\n  \"errorPattern\": \"\",\r\n  \"isEnabled\": 1,\r\n  \"owner\": \"\",\r\n  \"resolutionActions\": \"\"\r\n}
POST_actErrorMap_getByRequest_DBQuery=select * from NG_ACTIVATION.ACT_ERROR_MAP
response_Validation_actErrorMap_getByRequest=QAST0012

# PUT Request -  actErrorMap_update  
PUTRequest_actErrorMap_update_URL=https://nautilus-services-qa.cfappsawsnpeast-hto.ebiz.verizon.com/xsnc-details/actErrorMap/update
PUTRequest_actErrorMap_update__JSONBody={\r\n\"customMessage\": \"Rack issue at Activation\",\r\n\"errorCategory\": \"NAUTILUS\",\r\n  \"errorCode\": \"QAST0012\",\r\n  \"errorMapId\": \"223\",\r\n  \"errorPattern\": \"LMP Build failed\",\r\n  \"isEnabled\": 1,\r\n  \"owner\": \"NAUTILUS\",\r\n  \"resolutionActions\": \"Need to be investigated\"\r\n}
response_Validation_actErrorMap_update=Rack issue at Activation
PUTRequest_actErrorMap_update_DBQuery=select * from NG_ACTIVATION.ACT_ERROR_MAP
DB_Column_Custom_Message=CUSTOM_MESSAGE

# DELETE Request -   
DELETERequest_actErrorMap_actErrorMapId_actErrorMapId_URL=https://nautilus-services-qa.cfappsawsnpeast-hto.ebiz.verizon.com/xsnc-details/actErrorMap/actErrorMapId/{ErrorMapId}
DeleteRequest_DBQuery=select * from NG_ACTIVATION.ACT_ERROR_MAP
DB_Column_ErrorMapId=ERROR_MAP_ID
expectedAttribute=225
#query=seLect * fRom NG_ACTIVATION.ACT_ERROR_MAP where ERROR_MAP_ID='210'

#select * from NG_ACTIVATION.ACT_ERROR_MAP where ERROR_CODE = {test};
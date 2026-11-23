# ObjectEzmaxpartnerproductstageApi

All URIs are relative to *https://prod.api.appcluster01.ca-central-1.ezmax.com/rest*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1) | **GET** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/getEzmaxpartnerproductstagepermissions | Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagepermissions |
| [**ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1) | **GET** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/getEzmaxpartnerproductstagewebhooks | Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagewebhooks |
| [**ezmaxpartnerproductstageGetListV1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageGetListV1) | **GET** /1/object/ezmaxpartnerproductstage/getList | Retrieve Ezmaxpartnerproductstage list |
| [**ezmaxpartnerproductstageGetObjectV2**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageGetObjectV2) | **GET** /2/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID} | Retrieve an existing Ezmaxpartnerproductstage |
| [**ezmaxpartnerproductstageSubscribeV1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageSubscribeV1) | **POST** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/subscribe | Subscribe to the Ezmaxpartnerproductstage |
| [**ezmaxpartnerproductstageUnsubscribeV1**](ObjectEzmaxpartnerproductstageApi.md#ezmaxpartnerproductstageUnsubscribeV1) | **POST** /1/object/ezmaxpartnerproductstage/{pkiEzmaxpartnerproductstageID}/unsubscribe | Unsubscribe to the Ezmaxpartnerproductstage |


<a id="ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1"></a>
# **ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1**
> EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1(pkiEzmaxpartnerproductstageID)

Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagepermissions

### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    Integer pkiEzmaxpartnerproductstageID = 56; // Integer | 
    try {
      EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response result = apiInstance.ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1(pkiEzmaxpartnerproductstageID);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pkiEzmaxpartnerproductstageID** | **Integer**|  | |

### Return type

[**EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response**](EzmaxpartnerproductstageGetEzmaxpartnerproductstagepermissionsV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | The request failed. The element on which you were trying to work does not exists. Look for detail about the error in the body. |  -  |

<a id="ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1"></a>
# **ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1**
> EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1(pkiEzmaxpartnerproductstageID)

Retrieve an existing Ezmaxpartnerproductstage&#39;s Ezmaxpartnerproductstagewebhooks

### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    Integer pkiEzmaxpartnerproductstageID = 56; // Integer | 
    try {
      EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response result = apiInstance.ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1(pkiEzmaxpartnerproductstageID);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pkiEzmaxpartnerproductstageID** | **Integer**|  | |

### Return type

[**EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response**](EzmaxpartnerproductstageGetEzmaxpartnerproductstagewebhooksV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | The request failed. The element on which you were trying to work does not exists. Look for detail about the error in the body. |  -  |

<a id="ezmaxpartnerproductstageGetListV1"></a>
# **ezmaxpartnerproductstageGetListV1**
> EzmaxpartnerproductstageGetListV1Response ezmaxpartnerproductstageGetListV1(eOrderBy, iRowMax, iRowOffset, acceptLanguage, sFilter)

Retrieve Ezmaxpartnerproductstage list



### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    String eOrderBy = "pkiEzmaxpartnerproductstageID_ASC"; // String | Specify how you want the results to be sorted
    Integer iRowMax = 56; // Integer | 
    Integer iRowOffset = 0; // Integer | 
    HeaderAcceptLanguage acceptLanguage = HeaderAcceptLanguage.fromValue("*"); // HeaderAcceptLanguage | 
    String sFilter = "sFilter_example"; // String | 
    try {
      EzmaxpartnerproductstageGetListV1Response result = apiInstance.ezmaxpartnerproductstageGetListV1(eOrderBy, iRowMax, iRowOffset, acceptLanguage, sFilter);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageGetListV1");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **eOrderBy** | **String**| Specify how you want the results to be sorted | [optional] [enum: pkiEzmaxpartnerproductstageID_ASC, pkiEzmaxpartnerproductstageID_DESC, efksEzmaxcustomerCode_ASC, efksEzmaxcustomerCode_DESC, fkiEzmaxpartnerproductID_ASC, fkiEzmaxpartnerproductID_DESC, sEzmaxpartnerproductNameX_ASC, sEzmaxpartnerproductNameX_DESC, sEzmaxpartnerproductShortdescriptionX_ASC, sEzmaxpartnerproductShortdescriptionX_DESC, sEzmaxpartnerproductLogourlX_ASC, sEzmaxpartnerproductLogourlX_DESC, fkiEzmaxpartnerID_ASC, fkiEzmaxpartnerID_DESC, sEzmaxpartnerNameX_ASC, sEzmaxpartnerNameX_DESC, eEzmaxpartnerproductstageCode_ASC, eEzmaxpartnerproductstageCode_DESC, bEzmaxpartnerproductstagePublished_ASC, bEzmaxpartnerproductstagePublished_DESC, bEzmaxpartnerproductstageInstalled_ASC, bEzmaxpartnerproductstageInstalled_DESC] |
| **iRowMax** | **Integer**|  | [optional] |
| **iRowOffset** | **Integer**|  | [optional] [default to 0] |
| **acceptLanguage** | [**HeaderAcceptLanguage**](.md)|  | [optional] [enum: *, en, fr] |
| **sFilter** | **String**|  | [optional] |

### Return type

[**EzmaxpartnerproductstageGetListV1Response**](EzmaxpartnerproductstageGetListV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **406** | The URL is valid, but one of the Accept header is not defined or invalid. For example, you set the header \&quot;Accept: application/json\&quot; but the function can only return \&quot;Content-type: image/png\&quot; |  -  |

<a id="ezmaxpartnerproductstageGetObjectV2"></a>
# **ezmaxpartnerproductstageGetObjectV2**
> EzmaxpartnerproductstageGetObjectV2Response ezmaxpartnerproductstageGetObjectV2(pkiEzmaxpartnerproductstageID)

Retrieve an existing Ezmaxpartnerproductstage



### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    Integer pkiEzmaxpartnerproductstageID = 56; // Integer | The unique ID of the Ezmaxpartnerproductstage
    try {
      EzmaxpartnerproductstageGetObjectV2Response result = apiInstance.ezmaxpartnerproductstageGetObjectV2(pkiEzmaxpartnerproductstageID);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageGetObjectV2");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pkiEzmaxpartnerproductstageID** | **Integer**| The unique ID of the Ezmaxpartnerproductstage | |

### Return type

[**EzmaxpartnerproductstageGetObjectV2Response**](EzmaxpartnerproductstageGetObjectV2Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | The request failed. The element on which you were trying to work does not exists. Look for detail about the error in the body. |  -  |

<a id="ezmaxpartnerproductstageSubscribeV1"></a>
# **ezmaxpartnerproductstageSubscribeV1**
> EzmaxpartnerproductstageSubscribeV1Response ezmaxpartnerproductstageSubscribeV1(pkiEzmaxpartnerproductstageID, body)

Subscribe to the Ezmaxpartnerproductstage

### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    Integer pkiEzmaxpartnerproductstageID = 56; // Integer | 
    Object body = null; // Object | 
    try {
      EzmaxpartnerproductstageSubscribeV1Response result = apiInstance.ezmaxpartnerproductstageSubscribeV1(pkiEzmaxpartnerproductstageID, body);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageSubscribeV1");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pkiEzmaxpartnerproductstageID** | **Integer**|  | |
| **body** | **Object**|  | |

### Return type

[**EzmaxpartnerproductstageSubscribeV1Response**](EzmaxpartnerproductstageSubscribeV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | The request failed. The element on which you were trying to work does not exists. Look for detail about the error in the body. |  -  |

<a id="ezmaxpartnerproductstageUnsubscribeV1"></a>
# **ezmaxpartnerproductstageUnsubscribeV1**
> EzmaxpartnerproductstageUnsubscribeV1Response ezmaxpartnerproductstageUnsubscribeV1(pkiEzmaxpartnerproductstageID, body)

Unsubscribe to the Ezmaxpartnerproductstage

### Example
```java
// Import classes:
import eZmaxAPI.ApiClient;
import eZmaxAPI.ApiException;
import eZmaxAPI.Configuration;
import eZmaxAPI.auth.*;
import eZmaxAPI.models.*;
import com.ezmax.api.ObjectEzmaxpartnerproductstageApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://prod.api.appcluster01.ca-central-1.ezmax.com/rest");
    
    // Configure API key authorization: Authorization
    ApiKeyAuth Authorization = (ApiKeyAuth) defaultClient.getAuthentication("Authorization");
    Authorization.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //Authorization.setApiKeyPrefix("Token");

    ObjectEzmaxpartnerproductstageApi apiInstance = new ObjectEzmaxpartnerproductstageApi(defaultClient);
    Integer pkiEzmaxpartnerproductstageID = 56; // Integer | 
    Object body = null; // Object | 
    try {
      EzmaxpartnerproductstageUnsubscribeV1Response result = apiInstance.ezmaxpartnerproductstageUnsubscribeV1(pkiEzmaxpartnerproductstageID, body);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ObjectEzmaxpartnerproductstageApi#ezmaxpartnerproductstageUnsubscribeV1");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pkiEzmaxpartnerproductstageID** | **Integer**|  | |
| **body** | **Object**|  | |

### Return type

[**EzmaxpartnerproductstageUnsubscribeV1Response**](EzmaxpartnerproductstageUnsubscribeV1Response.md)

### Authorization

[Authorization](../README.md#Authorization)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | The request failed. The element on which you were trying to work does not exists. Look for detail about the error in the body. |  -  |


# \CancerTypeFilterAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCancerTypeFilter**](CancerTypeFilterAPI.md#CreateCancerTypeFilter) | **Post** /api/v1/cancer_type_filters | Create a cancer type filter
[**DeleteCancerTypeFilter**](CancerTypeFilterAPI.md#DeleteCancerTypeFilter) | **Delete** /api/v1/cancer_type_filters/{filter_id} | Delete a cancer type filter
[**GetCancerTypeFilter**](CancerTypeFilterAPI.md#GetCancerTypeFilter) | **Get** /api/v1/cancer_type_filters/{filter_id} | Get a single cancer type filter
[**GetCancerTypeFilters**](CancerTypeFilterAPI.md#GetCancerTypeFilters) | **Get** /api/v1/cancer_type_filters | Get all cancer type filters
[**UpdateCancerTypeFilter**](CancerTypeFilterAPI.md#UpdateCancerTypeFilter) | **Put** /api/v1/cancer_type_filters/{filter_id} | Replace a cancer type filter



## CreateCancerTypeFilter

> CreateCancerTypeFilter201Response CreateCancerTypeFilter(ctx).CreateCancerTypeFilterRequest(createCancerTypeFilterRequest).Execute()

Create a cancer type filter



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/HDRUK/gateway-api-go-sdk"
)

func main() {
	createCancerTypeFilterRequest := *openapiclient.NewCreateCancerTypeFilterRequest("0_0_2_60", "C50 Breast") // CreateCancerTypeFilterRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CancerTypeFilterAPI.CreateCancerTypeFilter(context.Background()).CreateCancerTypeFilterRequest(createCancerTypeFilterRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CancerTypeFilterAPI.CreateCancerTypeFilter``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCancerTypeFilter`: CreateCancerTypeFilter201Response
	fmt.Fprintf(os.Stdout, "Response from `CancerTypeFilterAPI.CreateCancerTypeFilter`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCancerTypeFilterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCancerTypeFilterRequest** | [**CreateCancerTypeFilterRequest**](CreateCancerTypeFilterRequest.md) |  | 

### Return type

[**CreateCancerTypeFilter201Response**](CreateCancerTypeFilter201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteCancerTypeFilter

> DeleteApplications200Response DeleteCancerTypeFilter(ctx, filterId).Execute()

Delete a cancer type filter



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/HDRUK/gateway-api-go-sdk"
)

func main() {
	filterId := "0_0_2_59" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CancerTypeFilterAPI.DeleteCancerTypeFilter(context.Background(), filterId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CancerTypeFilterAPI.DeleteCancerTypeFilter``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteCancerTypeFilter`: DeleteApplications200Response
	fmt.Fprintf(os.Stdout, "Response from `CancerTypeFilterAPI.DeleteCancerTypeFilter`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**filterId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCancerTypeFilterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteApplications200Response**](DeleteApplications200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCancerTypeFilter

> GetCancerTypeFilter200Response GetCancerTypeFilter(ctx, filterId).Execute()

Get a single cancer type filter



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/HDRUK/gateway-api-go-sdk"
)

func main() {
	filterId := "0_0_2_59" // string | Filter ID (e.g., 0_0, 0_0_2_59)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CancerTypeFilterAPI.GetCancerTypeFilter(context.Background(), filterId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CancerTypeFilterAPI.GetCancerTypeFilter``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCancerTypeFilter`: GetCancerTypeFilter200Response
	fmt.Fprintf(os.Stdout, "Response from `CancerTypeFilterAPI.GetCancerTypeFilter`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**filterId** | **string** | Filter ID (e.g., 0_0, 0_0_2_59) | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCancerTypeFilterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetCancerTypeFilter200Response**](GetCancerTypeFilter200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCancerTypeFilters

> GetCancerTypeFilters200Response GetCancerTypeFilters(ctx).ParentId(parentId).Level(level).Execute()

Get all cancer type filters



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/HDRUK/gateway-api-go-sdk"
)

func main() {
	parentId := int32(56) // int32 | Filter by parent ID (optional)
	level := int32(56) // int32 | Filter by hierarchy level (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CancerTypeFilterAPI.GetCancerTypeFilters(context.Background()).ParentId(parentId).Level(level).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CancerTypeFilterAPI.GetCancerTypeFilters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCancerTypeFilters`: GetCancerTypeFilters200Response
	fmt.Fprintf(os.Stdout, "Response from `CancerTypeFilterAPI.GetCancerTypeFilters`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCancerTypeFiltersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parentId** | **int32** | Filter by parent ID | 
 **level** | **int32** | Filter by hierarchy level | 

### Return type

[**GetCancerTypeFilters200Response**](GetCancerTypeFilters200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateCancerTypeFilter

> CreateCancerTypeFilter201Response UpdateCancerTypeFilter(ctx, filterId).UpdateCancerTypeFilterRequest(updateCancerTypeFilterRequest).Execute()

Replace a cancer type filter



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/HDRUK/gateway-api-go-sdk"
)

func main() {
	filterId := "0_0_2_59" // string | 
	updateCancerTypeFilterRequest := *openapiclient.NewUpdateCancerTypeFilterRequest("0_0_2_59", "C50 Breast", "0", NullableInt32(3), int32(0)) // UpdateCancerTypeFilterRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CancerTypeFilterAPI.UpdateCancerTypeFilter(context.Background(), filterId).UpdateCancerTypeFilterRequest(updateCancerTypeFilterRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CancerTypeFilterAPI.UpdateCancerTypeFilter``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateCancerTypeFilter`: CreateCancerTypeFilter201Response
	fmt.Fprintf(os.Stdout, "Response from `CancerTypeFilterAPI.UpdateCancerTypeFilter`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**filterId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCancerTypeFilterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateCancerTypeFilterRequest** | [**UpdateCancerTypeFilterRequest**](UpdateCancerTypeFilterRequest.md) |  | 

### Return type

[**CreateCancerTypeFilter201Response**](CreateCancerTypeFilter201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


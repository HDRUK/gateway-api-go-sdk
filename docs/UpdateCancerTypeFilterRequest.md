# UpdateCancerTypeFilterRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FilterId** | **string** |  | 
**Label** | **string** |  | 
**Description** | Pointer to **NullableString** |  | [optional] 
**Category** | Pointer to **NullableString** |  | [optional] 
**PrimaryGroup** | Pointer to **NullableString** |  | [optional] 
**Count** | **string** |  | 
**ParentId** | **NullableInt32** |  | 
**SortOrder** | **int32** |  | 

## Methods

### NewUpdateCancerTypeFilterRequest

`func NewUpdateCancerTypeFilterRequest(filterId string, label string, count string, parentId NullableInt32, sortOrder int32, ) *UpdateCancerTypeFilterRequest`

NewUpdateCancerTypeFilterRequest instantiates a new UpdateCancerTypeFilterRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateCancerTypeFilterRequestWithDefaults

`func NewUpdateCancerTypeFilterRequestWithDefaults() *UpdateCancerTypeFilterRequest`

NewUpdateCancerTypeFilterRequestWithDefaults instantiates a new UpdateCancerTypeFilterRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFilterId

`func (o *UpdateCancerTypeFilterRequest) GetFilterId() string`

GetFilterId returns the FilterId field if non-nil, zero value otherwise.

### GetFilterIdOk

`func (o *UpdateCancerTypeFilterRequest) GetFilterIdOk() (*string, bool)`

GetFilterIdOk returns a tuple with the FilterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterId

`func (o *UpdateCancerTypeFilterRequest) SetFilterId(v string)`

SetFilterId sets FilterId field to given value.


### GetLabel

`func (o *UpdateCancerTypeFilterRequest) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *UpdateCancerTypeFilterRequest) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *UpdateCancerTypeFilterRequest) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetDescription

`func (o *UpdateCancerTypeFilterRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateCancerTypeFilterRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateCancerTypeFilterRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateCancerTypeFilterRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *UpdateCancerTypeFilterRequest) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *UpdateCancerTypeFilterRequest) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetCategory

`func (o *UpdateCancerTypeFilterRequest) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *UpdateCancerTypeFilterRequest) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *UpdateCancerTypeFilterRequest) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *UpdateCancerTypeFilterRequest) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### SetCategoryNil

`func (o *UpdateCancerTypeFilterRequest) SetCategoryNil(b bool)`

 SetCategoryNil sets the value for Category to be an explicit nil

### UnsetCategory
`func (o *UpdateCancerTypeFilterRequest) UnsetCategory()`

UnsetCategory ensures that no value is present for Category, not even an explicit nil
### GetPrimaryGroup

`func (o *UpdateCancerTypeFilterRequest) GetPrimaryGroup() string`

GetPrimaryGroup returns the PrimaryGroup field if non-nil, zero value otherwise.

### GetPrimaryGroupOk

`func (o *UpdateCancerTypeFilterRequest) GetPrimaryGroupOk() (*string, bool)`

GetPrimaryGroupOk returns a tuple with the PrimaryGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryGroup

`func (o *UpdateCancerTypeFilterRequest) SetPrimaryGroup(v string)`

SetPrimaryGroup sets PrimaryGroup field to given value.

### HasPrimaryGroup

`func (o *UpdateCancerTypeFilterRequest) HasPrimaryGroup() bool`

HasPrimaryGroup returns a boolean if a field has been set.

### SetPrimaryGroupNil

`func (o *UpdateCancerTypeFilterRequest) SetPrimaryGroupNil(b bool)`

 SetPrimaryGroupNil sets the value for PrimaryGroup to be an explicit nil

### UnsetPrimaryGroup
`func (o *UpdateCancerTypeFilterRequest) UnsetPrimaryGroup()`

UnsetPrimaryGroup ensures that no value is present for PrimaryGroup, not even an explicit nil
### GetCount

`func (o *UpdateCancerTypeFilterRequest) GetCount() string`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *UpdateCancerTypeFilterRequest) GetCountOk() (*string, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *UpdateCancerTypeFilterRequest) SetCount(v string)`

SetCount sets Count field to given value.


### GetParentId

`func (o *UpdateCancerTypeFilterRequest) GetParentId() int32`

GetParentId returns the ParentId field if non-nil, zero value otherwise.

### GetParentIdOk

`func (o *UpdateCancerTypeFilterRequest) GetParentIdOk() (*int32, bool)`

GetParentIdOk returns a tuple with the ParentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentId

`func (o *UpdateCancerTypeFilterRequest) SetParentId(v int32)`

SetParentId sets ParentId field to given value.


### SetParentIdNil

`func (o *UpdateCancerTypeFilterRequest) SetParentIdNil(b bool)`

 SetParentIdNil sets the value for ParentId to be an explicit nil

### UnsetParentId
`func (o *UpdateCancerTypeFilterRequest) UnsetParentId()`

UnsetParentId ensures that no value is present for ParentId, not even an explicit nil
### GetSortOrder

`func (o *UpdateCancerTypeFilterRequest) GetSortOrder() int32`

GetSortOrder returns the SortOrder field if non-nil, zero value otherwise.

### GetSortOrderOk

`func (o *UpdateCancerTypeFilterRequest) GetSortOrderOk() (*int32, bool)`

GetSortOrderOk returns a tuple with the SortOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSortOrder

`func (o *UpdateCancerTypeFilterRequest) SetSortOrder(v int32)`

SetSortOrder sets SortOrder field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



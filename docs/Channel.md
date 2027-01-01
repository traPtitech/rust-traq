# Channel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** | チャンネルUUID | 
**parent_id** | **uuid::Uuid** | 親チャンネルUUID。ルートチャンネルの場合は `00000000-0000-0000-0000-000000000000` を返します。 | 
**archived** | **bool** | チャンネルがアーカイブされているかどうか | 
**force** | **bool** | 強制通知チャンネルかどうか | 
**topic** | **String** | チャンネルトピック | 
**name** | **String** | チャンネル名 | 
**children** | **Vec<uuid::Uuid>** | 子チャンネルのUUID配列 | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



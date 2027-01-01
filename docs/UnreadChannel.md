# UnreadChannel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **uuid::Uuid** | チャンネルUUID | 
**count** | **i32** | 未読メッセージ数 | 
**noticeable** | **bool** | 自分宛てメッセージが含まれているかどうか | 
**since** | **chrono::DateTime<chrono::FixedOffset>** | チャンネルの最古の未読メッセージの日時 | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** | チャンネルの最新の未読メッセージの日時 | 
**oldest_message_id** | **uuid::Uuid** | チャンネルの最古の未読メッセージのID。同時刻の場合は最小のID | 
**latest_message_id** | **uuid::Uuid** | チャンネルの最新の未読メッセージのID。同時刻の場合は最大のID | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



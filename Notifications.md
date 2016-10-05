Notifications are an attempt to notify volunteers

## Notifications
    have_many recipients
    status => Pending, Active, Cancelled, Complete, Expired

## Recipients
    belongs_to person
    has_many conversations
    Status => Acknowledged, 
    Response_channel => Manual, email, voice, text(SMS)
    Response_time

## Conversation
    has_many messages
    belongs_to recipient
    channel

## Messages
    belongs_to conversation
    direction => inbound, outbound
    status => pending, sent, acknowledged, failure
    message_time
    message => string
    (sid) what twilio uses to id message, or hash if it's an email
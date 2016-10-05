Notifications are an attempt to notify volunteers

## Notifications
    have_many recipients
    belongs_to event or task or nothing ?
    status => Pending, Active, Cancelled, Complete, Expired
    time_to_live => Hours, How long to keep trying to notify non-responders
    interval => minutes, how frequently to send duplicate messages
    iterations_to_escalation => integer, how many texts before voice calls
    scheduled_start_time
    start_time
    author
    departments and divisions (serialize or join table ?)
    groups => Available, Assigned (in the future ?), Unavailable, Unknown

## Recipients
    belongs_to person
    has_many conversations
    Status => Acknowledged, No Response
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
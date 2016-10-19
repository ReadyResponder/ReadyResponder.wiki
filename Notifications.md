Notifications are an attempt to notify volunteers, probably regarding some event.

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
    subject => string
    body => text
    departments and divisions (serialize or join table ?)
    groups => Available, Assigned (in the future ?), Unavailable, Unknown
    channels => E-mail, Voice, Text

## Recipients
    Recipients show who is going to get a message
    belongs_to notification
    belongs_to person
    has_many conversations
    Status => Acknowledged, Unacknowledged
    Response_channel => Manual, E-mail, Voice, Text
    Response_time => Datetime

## Conversation
    Conversation is to track several messages back and forth on the same channel
    has_many messages
    belongs_to recipient
    channel

## Messages
    belongs_to conversation
    direction => inbound, outbound
    status => Pending, Sent, Responded, Failure
    sent_time => datetime
    subject => string
    body => text
    (sid) what twilio uses to id message, or hash if it's an email
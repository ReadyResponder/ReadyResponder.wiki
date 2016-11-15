Notifications are an attempt to notify volunteers regarding some event.

## Notifications
    have_many recipients
    belongs_to event ( In later versions, belongs to task or nothing )
    status* => Scheduled, Active, In-Progress, Cancelled, Complete, Expired
    time_to_live => Hours, How long to keep trying to notify non-responders
    interval => Minutes, how frequently to send duplicate messages
    iterations_to_escalation => integer, how many texts before voice calls
    scheduled_start_time => DateTime
    start_time => DateTime
    belongs to person, as author 
    subject => string ( This is used for text messages )
    body => text ( This is ignored for text messages )
    departments and divisions (serialize or join table ?) ( Future iteration )
    groups => Available, Unavailable, Unknown, (Assigned, in the future), 
    channels => E-mail, Voice, Text
    
    *Valid status transitions: 
      'New' => 'Scheduled', 'Active',
      'Scheduled' => 'Active', 'Cancelled',
      'Active' => 'Cancelled', 'In-Progress'**
      'In-Progress' => 'Cancelled', 'Complete'**, 'Expired'**
      'Cancelled' => none,
      'Complete' => none,
      'Expired' => none
      ** denotes that the state is only set by job/task

## Recipients
    Recipients show who is going to get a message
    belongs_to notification
    belongs_to person
    has_many messages
    Status => Acknowledged, Unacknowledged, __Cancelled__
    Response_channel => Manual, E-mail, Voice, Text
    __response_id => the ID of the message that acknowledged this notification for this recipient__
    Response_time => Datetime

## Conversation This will no longer be supported, as it isn't possible to know to which message they're responding.
    
## Messages
    belongs_to recipient
    direction => inbound, outbound
    status => Pending, Sent, Failure
    sent_time => datetime
    subject => string
    body => text
    channel => Text, E-Mail, Voice, Manual
    (sid) what twilio uses to id message, or hash if it's not Twilio
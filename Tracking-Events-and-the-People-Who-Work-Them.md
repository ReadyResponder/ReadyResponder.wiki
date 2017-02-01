The key purpose of Ready Responder is to place the right people in the right place at the right time with the right equipment. 
Scheduling is hard.

### Events 

Some events are pre-scheduled, such as parades and road races. An Event should be created well in advance when possible, so that people are able to plan ahead. If the event is a true emergency, this is not always possible. When the event is reasonably close, perhaps two weeks away, you should begin requesting availability. When creating events you should also create the tasks if possible. (A future version should allow 'template' events or copying an existing event that have the tasks defined, and can be reused year after year. Two excellent use cases of this would be town events or opening a shelter.)

* **title**
* **description**
* **start_time**
* **end_time**
* **duration**
* **location**
* **category**
* **status**
* **comments**
* **id_code** This is used to allow signing in quickly, perhaps via IVR
* **course_id** If this was a training event, what was the course **subclass ?**
* **instructor** If this was a training event, who was the instructor
* **error_code** An event might have an error if timecards are incomplete
* **created_at**
* **updated_at**

### Tasks

Tasks are what needs to be done during an event. Tasks should specify the skills needed to complete the task. Specifying the skills at this time helps to control who is notified. Only people who are qualified to perform at least one of the tasks will be notified, unless this is over-ridden. Currently, tasks can not call for equipment, but this may change in the future. **Not sure if tasks should only have one assignee, or we could say that one task requires two people.**

* **start_time** Captures both Date and Time
* **end_time** Captures both Date and Time
* **subject** A short line describing the Task
* **description** Additional details about this assignment
* **priority** How important is this task ( High, Medium, Low)
* **skills** This represents the join table to the available skills
* **event_id** This represents the join table to the Events. This would allow a summary

### Requirements

A Task has one or more requirements. If the Event is opening a shelter, a Task might be staffing a medical intake station. This would have several requirements, based on local policy. One would be to have an EMT there. Another could be to have a police officer. So that means there would be two people at the station. If there were a police officer who was also an EMT, that would not satisfy both requirements. 
Additionally, you might want to have a ham radio operator there, so you could get in touch with the Emergency Operations Center (EOC) without having to tie up your main radio frequency. This is a floating requirement, because either person could already have this skill, in which case there would still only be two people at the desk. If neither the EMT nor the police officer had their license, then you would need a third person to meet this requirement. Finally there are optional requirements. These are nice-to-haves. You may want someone fluent in Spanish, if your community had a Spanish population. If anyone had this skill, the requirement is met. If no one does, the task is still Adequately staffed.

### Assignments

An Assignment records which Person is given which Task. Obviously, the person being given the assignment should have the skills required. A Task may have a long enough duration that is will need multiple people to fulfill the requirements.

* **start_time** Captures both Date and Time
* **end_time** Captures both Date and Time
* **task_id** This represents the join table to the Tasks.
* **person_id** To link this record to the Person

### Availability
People should create enough Availability entries to cover the duration of the event. This will usually be one, since events such as road races have only a short duration. However, if it is a multi-day event, such as shelter management, people would certainly need to create multiple Availability records, showing some availability and some unavailability. Note that people should create an entry, even if they are unavailable. People that do not respond after a certain amount of time after a notification will be chastised. People can enter unavailability separate from an event to capture things such as vacations. They are then seen as unavailable for any event that may happen. 
Availability records have the following attributes: 

* **status**  (Available, Unavailable)
* **start_time** Captures both Date and Time
* **end_time** Captures both Date and Time
* **person_id** To link this record to the Person
* **event_id** This represents the join table to the Events. This may be optional, as someone could be generally unavailable, like medical leave
* **reason** A string; usually used to explain unavailability, such as 'vacation'
* **comments** For whatever is needed

### Timecards
When people actually work, this creates a timecard record. This is a record of time actually worked. It does not need to be linked to an Assignment or Availability. It should be tied to an Event, so there can be a summary of Hours at the end of the event. It should not be tied to a task, as it is not a one-to-one relation. People might only be available for a portion of a Task, or a Task might be so short that someone could complete two tasks during one period of a Timecard. When an event ends, it will change the UI so that new timecards cannot be created. When an event is locked, a timecard can only be edited or added by a manager. This may be tracked by the authorization code, or could be handled by a "editability" attribute.
Timecards have the following attributes:

* **person_id** To link this record to the Person
* **event_id** This represents the join table to the Events. This would allow a summary
* **start_time** Captures both Date and Time
* **end_time** Captures both Date and Time
* **comments** For whatever is needed

### Scans

The Scan model name refers to barcode scans, or other automated data collection around where people are and when. This might include bluetooth sniffing for cell phones, or REST calls from a RaspberryPi.

* **scanner_id** Where did this information come from
* **scan_time** When did it happen. This could be crucial if scans are buffered
* **scan_type** A category, allowing different decoding for different scans
* **content** This is what was in the barcode
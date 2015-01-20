<table>
   <th>Nr.</th>
   <th>Name</th>
   <th>Supported</th>
   <tr>
      <td>1</td>
      <td>NoneStartEvent</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>2</td>
      <td>ConditionalStartEvent</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>3</td>
      <td>MessageStartEvent</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>4</td>
      <td>SignalStartEvent</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>5</td>
      <td>TimerStartEvent</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>6</td>
      <td>MultipleStartEvent</td>
      <td>Yes</td>
   </tr>
</table>

<h1>The NoneStartEvent</h1>

The NoneStartEvent has no defined trigger. This means that the process starts when the start event is invoked.
NoneStartEvents can be invoked by the <code>RuntimeService</code>.

```java
public interface RuntimeService {
   Future<ProcessInstance> startProcessById(String id);
   Future<ProcessInstance> startProcessById(String id, Map<String, Object> variables);
}
```

The <code>id</code> argument of the <code>startProcessById</code> method represents the ID of the BPMN business process. This ID has to be unique among all deployed business models.

```xml
<process id="process-id" isExecutable="true" />
```

<h1>The ConditionalStartEvent</h1>
The trigger of a ConditionalStartEvent is represented by a spring bean of type <code>BusinessCondition</code>. The xml definition of a ConditionalStartEvent is linked with a <code>BusinessCondition</code> spring bean by the beanName.

```xml
<startEvent id="startevent1" >
   <conditionalEventDefinition>
      <condition>beanName</condition>
   </conditionalEventDefinition>
</startEvent>
```

A concrete BusinessCondition bean implements an evaluate method which determines if the start event should be invoked or not. In order to use a set of arguments for the evaluation the <code>BusinessConditionContext</code> instance can be used to transfer additional information.

```java
public interface BusinessCondition {
    boolean evaluate(BusinessConditionContext context);
    String getBeanName();
}
```

<h1>The MessageStartEvent</h1>

A MessageStartEvent starts a process when a message from a participant arrives. A start event message can be send by invoking the startProcessByMessage method of the <code>RuntimeService</code> instance.

```java
public interface RuntimeService {
	Future<ProcessInstance> startProcessByMessage(String messageRef);
	Future<ProcessInstance> startProcessByMessage(String messageRef, Map<String, Object> variables);
}
```
The message reference of a message start event is defined within the <code>messageEventDefinition</code> element of the <code>startEvent</code> tag.

```xml
<message id="message" name="message" />
  
<process id="process-id" isExecutable="true">
   <startEvent id="startevent1" >
      <messageEventDefinition messageRef="message" />
   </startEvent>
</process>
```

<h1>The SignalStartEvent</h1>

A SignalStartEvent starts a process when a signalfrom a participant arrives. A start event signal can be send by invoking the startProcessBySignal method of the <code>RuntimeService</code> instance.

```java
public interface RuntimeService {
	Future<ProcessInstance> startProcessBySignal(String signalRef);
	Future<ProcessInstance> startProcessBySignal(String signalRef, Map<String, Object> variables);
}
```
The signalreference of a signalstart event is defined within the <code>signalEventDefinition</code> element of the <code>startEvent</code> tag.

```xml
<signal id="signal" name="signal" />
  
<process id="process-id" isExecutable="true">
   <startEvent id="startevent1" >
      <signalEventDefinition signalRef="signal" />
   </startEvent>
</process>
```

<h1>The TimerStartEvent</h1>

A TimerStartEvent can be triggered by a specific time-date or a specific cycle.

<h3>timeDuration execution</h3>

The <code>timeDuration</code> defines the amount of time which should be used as a delay to start the process after deployment. The time duration setting is defined within the <code>timerEventDefinition</code> element of the <code>startEvent</code>. This setting can be defined in form of a ISO-8601 or Cron Trigger.

```xml
<startEvent id="startevent1" >
   <timerEventDefinition>
      <timeDuration>PT1S</timeDuration>
   </timerEventDefinition>
</startEvent>
```

<h3>timeCycle execution</h3>

The <code>timeCycle</code> defines the amount of time which should be used as a timer to start the process continuously. The time cycle setting is defined within the <code>timerEventDefinition</code> element of the <code>startEvent</code>. This setting can be defined in form of a ISO-8601 or Cron Trigger.

```xml
<startEvent id="startevent1" >
   <timerEventDefinition>
      <timeCycle>PT1S</timeCycle>
   </timerEventDefinition>
</startEvent>
```

<h3>timeDate execution</h3>
The <code>timeDate</code> defines the time when to start the process after deployment. The time date setting is defined within the <code>timerEventDefinition</code> element of the <code>startEvent</code>. This setting can be defined in form of a ISO-8601 or Cron Trigger.

```xml
<startEvent id="startevent1" >
   <timerEventDefinition>
      <timeDate>PT1S</timeDate>
   </timerEventDefinition>
</startEvent>
```

<h1>The MultipleStartEvent</h1>

The MultipleStartEvent defines a combination of various other start event types. MultipleStartEvent types defines two different execution scenarios:
<ul>
   <li>parallelMultiple</li>
   <li>non parallelMultiple</li>
</ul>
If a MultipleStartEvent is defined as <code>parallelMultiple</code> then all start event definitions have to be invoked to trigger the process. In contrast to that a MultipleStartEvent in non parallel multiple mode triggers the process if one of the defined start events is invoked.

```xml
<startEvent id="startevent" parallelMultiple="true|false">
   <signalEventDefinition signalRef="signal" />
   <messageEventDefinition messageRef="message" />
</startEvent>
```
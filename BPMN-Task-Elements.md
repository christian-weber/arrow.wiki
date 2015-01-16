<h1>Supported Elements</h1>

The Arrow framework supports the following set of Task elements which are defined in the BPMN 2.0 specification.

<table>
   <th>Nr</th>
   <th>Name</th>
   <th>Supported</th>
   <tr>
      <td>1</td>
      <td>ServiceTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>2</td>
      <td>ScriptTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>3</td>
      <td>UserTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>4</td>
      <td>BusinessRuleTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>5</td>
      <td>CallActivityTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>6</td>
      <td>ManualTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>7</td>
      <td>ReceiveTask</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>8</td>
      <td>SendTask</td>
      <td>Yes</td>
   </tr>
</table>

<h1>The ServiceTask</h1>

A Service Task can be used to execute an external resource. A resource can be a Java Class, a spring bean
or a SpEL expression. The XML definition of the service task is embedded within the extensionElements element.

<h3>Executing a service class</h3>

```xml
<serviceTask id="servicetask1">
   <extensionElements>
      <extension:serviceClass>
         org.arrow.test.javadelegate.OneSecondBlockingJavaDelegate
      </extension:serviceClass>
   </extensionElements>
</serviceTask>
```

<h3>Executing a spring bean</h3>

```xml
<serviceTask id="servicetask1">
   <extensionElements>
      <extension:beanName>javaDelegateBean</extension:beanName>
   </extensionElements>
</serviceTask>
```

<h3>Executing a SpEL expression</h3>

The example shows a service task which executes a SpEL expression. The @ character is used to address
a spring bean. In this case <code>expressionBean</code> is the name of a spring bean. The second part of the 
SpEL expression (<code>.execute()</code>) specifies the method of the spring bean which should be executed.

```xml
<serviceTask id="servicetask1">
   <extensionElements>
      <extension:expression>@expressionBean.execute()</extension:expression>
   </extensionElements>
</serviceTask>
```

<h1>The ScriptTask</h1>

A script task executes a JSR 202 script. At the moment the following script languages are supported:
<ul>
   <li>groovy</li>
</ul>

```xml
<scriptTask id="scripttask1" scriptFormat="groovy">
   <script>
      println 'Test'
   </script>
</scriptTask>
```

<h1>The UserTask</h1>

The aim of a user task is to integrate a user for a process interaction. In contrast to a
ManualTask a UserTask is supported by the process engine.

```xml
<userTask id="usertask1" />
```

The execution of a user task interrupts the process execution until the user participates by finishing
the user task execution. A user task can be finished by the use of the ExecutionUserService.

```java
public interface ExecutionUserService {
    void finish(Execution execution);
}
```

<h1>The BusinessRuleTask</h1>

The business rule task type can be used to execute a drools business rule.
The XML definition of the business rule task is embedded within the extensionElements element.

```xml
<businessRuleTask id="businessruletask1">
   <extensionElements>
      <extension:ruleFormat format="drools"/>
      <extension:ruleSource source="HelloWorldKS"/>
      <extension:ruleData name="list" type="global"/>
      <extension:ruleData name="message" type="local"/>
   </extensionElements>
</businessRuleTask>
```

<h1>The CallActivityTask</h1>

A call activity task represents a reusable sub process.

```xml
<definitions>
   <process id="main-process">
      <callActivity id="callactivity" calledElement="sub-process" />
   </process>
   <process id="sub-process" />
</definitions>
```

<h1>The ManualTask</h1>

A manual task is a user task which is not supported by the process engine

```xml
<manualTask id="manualtask1" />
```

<h1>The ReceiveTask</h1>

ReceiveTasks interrupts a process execution until the incoming of a configured message.
The message is definied by the <code>messageRef</code> attribute.

```xml
<definitions>
   <message id="test-message" name="test-message" />
   <process>
      <receiveTask id="receivetask1" messageRef="test-message"  />
   </process>
</definitions>
```

<h1>The SendTask</h1>

A SendTask sends a message when executed. The message is definied by the <code>messageRef</code> attribute.

```xml
<definitions>
   <message id="test-message" name="test-message" />
   <process>
      <sendTask id="sendtask1" messageRef="test-message"  />
   </process>
</definitions>
```
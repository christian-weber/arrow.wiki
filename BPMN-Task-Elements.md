<h1>Supported Elements</h1>

The Arrow framework supports the following set of Gateway elements which are defined in the BPMN 2.0 specification.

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
      <td>The task type can be used to execute a drools business rule</td>
   </tr>
   <tr>
      <td>5</td>
      <td>CallActivityTask</td>
      <td>A call activity task represents a reusable sub process</td>
   </tr>
   <tr>
      <td>6</td>
      <td>ManualTask</td>
      <td>A manual task is a user task which is not supported by the process engine</td>
   </tr>
   <tr>
      <td>7</td>
      <td>ReceiveTask</td>
      <td>ReceiveTasks interrupts a process execution until the incoming of a configured message</td>
   </tr>
   <tr>
      <td>8</td>
      <td>SendTask</td>
      <td>A SendTask sends a message when executed</td>
   </tr>
</table>

<h1>The ServiceTask</h1>

A Service Task can be used to execute a external resource. A resource can be a Java Class, a spring bean
or a SpEl expression. The XML definition of the service task is embedded within the extensionElements element.

```xml
<serviceTask id="servicetask1">
   <extensionElements>
      <extension:serviceClass>
         org.arrow.test.javadelegate.OneSecondBlockingJavaDelegate
      </extension:serviceClass>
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
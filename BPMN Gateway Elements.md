<h2>Supported BPMN Elements</h2>

The Arrow framework supports the following set of Gateway elements which are defined in the BPMN 2.0 specification.

<table>
   <th>Nr.</th>
   <th>Name</th>
   <th>Supported</th>
   <tr>
      <td>1</td>
      <td>Exclusive Gateway</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>2</td>
      <td>Inclusive Gateway</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>3</td>
      <td>Event based Gateway</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>4</td>
      <td>Parallel Gateway</td>
      <td>Yes</td>
   </tr>
   <tr>
      <td>5</td>
      <td>Complex Gateway</td>
      <td>Yes</td>
   </tr>
</table>

<h2>The exclusive Gateway</h2>

The exclusive gateway defines a OR gatter element which can be used to select a sequence flow branch out of a set of possible branches. The condition for the sequence flow evaluation is defined as a spring expression within the <code>conditionExpression</code> element of the <code>sequenceFlow</code> element. For further information see <a href="http://docs.spring.io/spring/docs/current/spring-framework-reference/html/expressions.html">SpEL</a>.

```xml
<exclusiveGateway id="exclusivegateway1" name="Exclusive Gateway" />
<sequenceFlow sourceRef="exclusivegateway1" targetRef="targetElement1">
   <conditionExpression>#var == 1</conditionExpression>
</sequenceFlow>
<sequenceFlow sourceRef="exclusivegateway1" targetRef="targetElement2">
   <conditionExpression>#var == 2</conditionExpression>
</sequenceFlow>
```

<h2>The inclusive Gateway</h2>

The inclusive gateway defines an AND/OR gatter element which can be used to select one, multiple of none sequence flow branches out of a set of possible branches. The condition for the sequence flow evaluation is defined as a spring expression within the <code>conditionExpression</code> element of the <code>sequenceFlow</code> element. For further information see <a href="http://docs.spring.io/spring/docs/current/spring-framework-reference/html/expressions.html">SpEL</a>.

```xml
<inclusiveGateway id="inclusivegateway1" name="Inclusive Gateway" />
<sequenceFlow sourceRef="inclusivegateway1" targetRef="targetElement1">
   <conditionExpression>#var == 1</conditionExpression>
</sequenceFlow>
<sequenceFlow sourceRef="inclusivegateway1" targetRef="targetElement2">
   <conditionExpression>#var == 2</conditionExpression>
</sequenceFlow>
```

<h2>The event based Gateway</h2>

The use case of an event based gateway is to determine an exclusive sequence flow or parallel sequence flows by evaluating the intermediate event definitions which are conntected to the event based gateway type.

```xml
<eventBasedGateway id="gateway1" eventGatewayType="Exclusive|Parallel" />
<sequenceFlow sourceRef="gateway1" targetRef="event1" />
<sequenceFlow sourceRef="gateway1" targetRef="event2" />
<intermediateCatchEvent id="event1">
   <signalEventDefinition signalRef="signal1" />
</intermediateCatchEvent>
<intermediateCatchEvent id="event2">
   <messageEventDefinition messageRef="message1" />
</intermediateCatchEvent>
```

<h2>The Parallel Gateway</h2>
The parallel gateway element can be used to run multiple sequence flow branches in parallel. This means that all bpmn elements, which are defined in the branche are executed in a parallel manner.

<h2>The Complex Gateway</h2>

The complex gateway can be used to define a joining or forking behavior by the use of a <code>TransitionEvaluation</code> instance. The <code>TransitionEvaluation</code> interface defines the two methods <code>fork</code> and <code>join</code> to define the fork and join behavior of the complex gateway.

```java
public interface TransitionEvaluation {

   void fork(Execution execution);

   boolean join(Execution execution);

}
```

The XML definition of the complex gateway is embedded within the <code>extensionElements</code> element.
```xml
<complexGateway id="complexgateway1" name="complex Gateway">
   <extensionElements>
      <class>org.arrow.CustomTransitionEvaluation</class>
   </extensionElements>
</complexGateway>
```
<h2>Supported BPMN Elements</h2>

The Arrow framework supports the following set of Gateway elements, defined in the BPMN 2.0 specification.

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
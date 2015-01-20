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
The trigger of a ConditionalStartEvent is a spring bean of type business condition.

```java
public interface BusinessCondition {

    boolean evaluate(BusinessConditionContext context);
    String getBeanName();

    public static class BusinessConditionContext {

        private final Map<String, Object> variables = new HashMap<>();

        public Map<String, Object> getVariables() {
            return variables;
        }

        public void addVariable(String key, Object value) {
            this.variables.put(key, value);
        }

    }

}
```

```xml
<startEvent id="startevent1" >
   <conditionalEventDefinition>
      <condition>beanName</condition>
   </conditionalEventDefinition>
</startEvent>
```
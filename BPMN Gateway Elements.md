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

<code>
public interface TransitionEvaluation {<br />
    void fork(Execution execution);
    boolean join(Execution execution);<br />
}
</code>

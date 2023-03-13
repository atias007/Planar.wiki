# CLI Commands Reference

### `cluster`

<table>
  <tr>
   <td colspan="2" ><strong><code>cluster</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>hc|health-check</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>nodes</code>
   </td>
   <td>
   </td>
  </tr>
</table>

<br/>

<table>
  <tr>
   <td colspan="2" ><strong><code>config</code></strong>
   </td>
  </tr>
  <tr>
   <td width="200px"><code>add|upsert</code>
   </td>
   <td><code>&lt;key> &lt;value></code>
   </td>
  </tr>
  <tr>
   <td><code>flush</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>get</code>
   </td>
   <td><code>&lt;key></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;key></code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>group</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>add</code>
   </td>
   <td><code>&lt;name></code>
   </td>
  </tr>
  <tr>
   <td><code>exclude</code>
   </td>
   <td><code>&lt;group id> &lt;user id></code>
   </td>
  </tr>
  <tr>
   <td><code>get</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>join</code>
   </td>
   <td><code>&lt;group id> &lt;user id></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>update</code>
   </td>
   <td><code>&lt;id> &lt;name> &lt;value></code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>history</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>count</code>
   </td>
   <td><code>[&lt;hours>]</code>
   </td>
  </tr>
  <tr>
   <td><code>data</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>ex</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>get</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>last</code>
   </td>
   <td><code>[&lt;last days>]</code>
   </td>
  </tr>
  <tr>
   <td><code>log</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td><code>[-a|--asc]</code> <code>[-f|--from &lt;from date>] [-j|--job &lt;id>] [-jb|job-group &lt;job group>] [-jt|--job-type &lt;value>] [-r|--rows &lt;rows>] [-s|--status &lt;Running|Success|Fail|Veto>] [-t|--to &lt;to date>] </code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>job</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>add</code>
   </td>
   <td><code>&lt;folder></code>
   </td>
  </tr>
  <tr>
   <td><code>data</code>
   </td>
   <td><code>&lt;id> &lt;upsert|remove> [&lt;key>] [&lt;value>]</code>
   </td>
  </tr>
  <tr>
   <td><code>get|inspect</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>invoke</code>
   </td>
   <td><code>&lt;id> [-n|--now &lt;now_value:"dd/mm/yyyy hh:mm">]</code>
   </td>
  </tr>
  <tr>
   <td><code>jobfile</code>
   </td>
   <td><code>&lt;name></code>
   </td>
  </tr>
  <tr>
   <td><code>jobfiles</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td><code>[-a|--all] [-q|--quiet] [-s|--system] [-t|--type &lt;value>]</code>
   </td>
  </tr>
  <tr>
   <td><code>next</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>pause</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>pause-all</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>prev</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>resume</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>resume-all</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>running</code>
   </td>
   <td><code>[&lt;fire instance id>] [-d|--details] [-it|--iterative] [-q|--quiet]</code>
   </td>
  </tr>
  <tr>
   <td><code>running-ex</code>
   </td>
   <td><code>&lt;fire instance id></code>
   </td>
  </tr>
  <tr>
   <td><code>running-log</code>
   </td>
   <td><code>&lt;fire instance id></code>
   </td>
  </tr>
  <tr>
   <td><code>settings</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>stop</code>
   </td>
   <td><code>[&lt;fire instance id>]</code>
   </td>
  </tr>
  <tr>
   <td><code>test</code>
   </td>
   <td><code>&lt;id> [-n|--now &lt;now_value:"dd/mm/yyyy hh:mm">]</code>
   </td>
  </tr>
  <tr>
   <td><code>update</code>
   </td>
   <td><code>&lt;folder> [all, all-job, all-trigger, job, job-data, properties, triggers, triggers-data]</code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>monitor</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>add</code>
   </td>
   <td><code>[-a|--arguments &lt;value>] [-e|--event &lt;value>] [-g|--group &lt;value>] [-h|--hook &lt;value>] [-jg|--job-group &lt;value>] [-n|--name &lt;value>] [-t|--title &lt;value>]</code>
<p>
<code>[leave empty to open wizard...]</code>
   </td>
  </tr>
  <tr>
   <td><code>events</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>hooks</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td><code>[&lt;job id | job group>]</code>
   </td>
  </tr>
  <tr>
   <td><code>reload</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>test</code>
   </td>
   <td><code>&lt;hook> &lt;execution-fail|execution-success|execution-start|</code>
<p>
<code>execution-end|job-added|scheduler-started> &lt;group id></code>
   </td>
  </tr>
  <tr>
   <td><code>update</code>
   </td>
   <td><code>&lt;id> &lt;name> &lt;value></code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>service</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>calendars</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>env</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>hc|health-check</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>info</code>
   </td>
   <td><code>[&lt;key>]</code>
   </td>
  </tr>
  <tr>
   <td><code>log-level</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>login</code>
   </td>
   <td><code>&lt;host> &lt;port> [-s|--ssl] [-u|--user &lt;user>] [-p|--password &lt;password>] [-r|--remember] [-rd|--remember-days] [-it|--iterative] </code>
<p>
<code>[-c|--color &lt;yellow|green|red|lime|aqua|blue| invert-white|invert-yellow|invert-red|invert-purple|</code>
<p>
<code>invert-aqua| invert-green>]</code>
   </td>
  </tr>
  <tr>
   <td><code>logout</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>start</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>stop</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>version</code>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>trace</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>ex</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td><code>[-r|--rows &lt;rows>] [-a|--asc] [-f|--from &lt;from date>] [-t|--to &lt;to date>] [-l|--level &lt;Verbose|Debug|Information|Warning|Error|Fatal>]</code>
   </td>
  </tr>
  <tr>
   <td><code>prop</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>trigger</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>all-paused</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>cronexpr</code>
   </td>
   <td><code>&lt;cron expression></code>
   </td>
  </tr>
  <tr>
   <td><code>data</code>
   </td>
   <td><code>&lt;trigger id> &lt;upsert|remove|clear> [&lt;key>] [&lt;value>]</code>
   </td>
  </tr>
  <tr>
   <td><code>get</code>
   </td>
   <td><code>&lt;trigger id></code>
   </td>
  </tr>
  <tr>
   <td><code>pause</code>
   </td>
   <td><code>&lt;trigger id></code>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;trigger id></code>
   </td>
  </tr>
  <tr>
   <td><code>resume</code>
   </td>
   <td><code>&lt;trigger id></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td><code>&lt;job id> [-q|--quiet]</code>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong><code>user</code></strong>
   </td>
  </tr>
  <tr>
   <td><code>add</code>
   </td>
   <td><code>-u|--username &lt;username> -f|--firstname &lt;firstname> [-l|--lastname &lt;lastname>] [-e|--email &lt;email>] [-p|--phone-number &lt;phone number>] </code>
<p>
<code>[leave empty to open wizard...]</code>
   </td>
  </tr>
  <tr>
   <td><code>get</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>ls|list</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>remove|delete</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>reset-password</code>
   </td>
   <td><code>&lt;id></code>
   </td>
  </tr>
  <tr>
   <td><code>update</code>
   </td>
   <td><code>&lt;id> &lt;property name> &lt;property value></code>
   </td>
  </tr>
</table>


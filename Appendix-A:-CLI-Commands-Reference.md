### cluster
<table>
	<tr>
		<td width="200px"><code>hc|health-check</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>max-concurrency</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>nodes</code></td>
		<td></td>
	</tr>
</table>
<br/>

### config
<table>
	<tr>
		<td width="200px"><code>add</code></td>
		<td><code>&lt;key&gt;</code> <code>[&lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>flush</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;key&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>load-json</code></td>
		<td><code>&lt;key&gt;</code> <code>&lt;filename&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>load-yml</code></td>
		<td><code>&lt;key&gt;</code> <code>&lt;filename&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-f|--flat]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>put</code></td>
		<td><code>&lt;key&gt;</code> <code>[&lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;key&gt;</code></td>
	</tr>
</table>
<br/>

### group
<table>
	<tr>
		<td width="200px"><code>add</code></td>
		<td><code>[&lt;name&gt;]</code> <code>[&lt;anonymous|viewer|tester|editor|administrator&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>exclude</code></td>
		<td><code>[&lt;name&gt;]</code> <code>[&lt;username&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>join</code></td>
		<td><code>[&lt;name&gt;]</code> <code>[&lt;username&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>roles</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>set-role</code></td>
		<td><code>[&lt;name&gt;]</code> <code>[&lt;role&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>update</code></td>
		<td><code>&lt;name&gt;</code> <code>&lt;property name&gt;</code> <code>&lt;value&gt;</code></td>
	</tr>
</table>
<br/>

### history
<table>
	<tr>
		<td width="200px"><code>count</code></td>
		<td><code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>data</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ex</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>last</code></td>
		<td><code>[&lt;last days&gt;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>log</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-a|--asc]</code> <code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-j|--job &lt;value&gt;]</code> <code>[-jg|--job-group &lt;value&gt;]</code> <code>[-jt|--job-type &lt;value&gt;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-s|--status &lt;running|success|fail|veto&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>summary</code></td>
		<td><code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
</table>
<br/>

### job
<table>
	<tr>
		<td width="200px"><code>add</code></td>
		<td><code>&lt;folder&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>all-audits</code></td>
		<td><code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>audit</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>cancel</code></td>
		<td><code>&lt;fire instance id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>data</code></td>
		<td><code>&lt;id&gt;</code> <code>&lt;put|remove&gt;</code> <code>&lt;key&gt;</code> <code>[&lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>describe</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get|inspect</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>invoke</code></td>
		<td><code>&lt;id&gt;</code> <code>[-d|--data &lt;value&gt;]</code> <code>[-n|--now &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>jobfile</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-a|--active]</code> <code>[-g|--group &lt;value&gt;]</code> <code>[-i|--inactive]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-q|--quiet]</code> <code>[-s|--system]</code> <code>[-t|--type &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>next</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>pause</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>pause-all</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>prev</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>queue-invoke</code></td>
		<td><code>&lt;id&gt;</code> <code>&lt;due date&gt;</code> <code>[-d|--data &lt;value&gt;]</code> <code>[-n|--now &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-t|--timeout &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>resume</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>resume-all</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>running</code></td>
		<td><code>[&lt;fire instance id&gt;]</code> <code>[-d|--details]</code> <code>[-it|--iterative]</code> <code>[-q|--quiet]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>running-ex</code></td>
		<td><code>&lt;fire instance id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>running-log</code></td>
		<td><code>&lt;fire instance id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>settings</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>test</code></td>
		<td><code>&lt;id&gt;</code> <code>[-d|--data &lt;value&gt;]</code> <code>[-n|--now &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>types</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>update</code></td>
		<td><code>&lt;id&gt;</code> <code>[&lt;no-data|job-data|triggers-data|all&gt;]</code></td>
	</tr>
</table>
<br/>

### metrics
<table>
	<tr>
		<td width="200px"><code>concurrent</code></td>
		<td><code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>job-counters</code></td>
		<td><code>[&lt;from date&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>max-concurrent</code></td>
		<td><code>[ &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[ &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>rebuild</code></td>
		<td></td>
	</tr>
</table>
<br/>

### monitor
<table>
	<tr>
		<td width="200px"><code>add</code></td>
		<td><code>[-a|--arguments &lt;value&gt;]</code> <code>[-e|--event &lt;value&gt;]</code> <code>[-g|--group &lt;value&gt;]</code> <code>[-h|--hook &lt;value&gt;]</code> <code>[-jg|--job-group &lt;value&gt;]</code> <code>[-jn|--job-name &lt;value&gt;]</code> <code>[-t|--title &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>events</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get-alert</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>hooks</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>ls-alerts|list-alerts</code></td>
		<td><code>[-a|--asc &lt;value&gt;]</code> <code>[-e|--errors &lt;value&gt;]</code> <code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-g|--group &lt;value&gt;]</code> <code>[-h|--hook &lt;value&gt;]</code> <code>[-j|--job &lt;value&gt;]</code> <code>[-jg|--job-group &lt;value&gt;]</code> <code>[-mi|--monitor-id &lt;value&gt;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-tl|--title &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[&lt;job id | job group&gt;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>reload</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>try</code></td>
		<td><code>&lt;hook&gt;</code> <code>&lt;event&gt;</code> <code>&lt;group name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>update</code></td>
		<td><code>&lt;id&gt;</code> <code>&lt;property name&gt;</code> <code>&lt;value&gt;</code></td>
	</tr>
</table>
<br/>

### report
<table>
	<tr>
		<td width="200px"><code>disable</code></td>
		<td><code>&lt;report&gt;</code> <code>&lt;daily|weekly|monthly|quarterly|yearly&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>enable</code></td>
		<td><code>&lt;report&gt;</code> <code>&lt;daily|weekly|monthly|quarterly|yearly&gt;</code> <code>[-g|--group &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;report&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>group</code></td>
		<td><code>&lt;report&gt;</code> <code>&lt;daily|weekly|monthly|quarterly|yearly&gt;</code> <code>[-g|--group &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>periods</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>run</code></td>
		<td><code>&lt;report&gt;</code> <code>&lt;daily|weekly|monthly|quarterly|yearly&gt;</code> <code>[-g|--group &lt;value&gt;]</code></td>
	</tr>
</table>
<br/>

### service
<table>
	<tr>
		<td width="200px"><code>calendars</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>env</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>flush-logins</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>halt</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>hc|health-check</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>info</code></td>
		<td><code>[&lt;key&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>log-level</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>login</code></td>
		<td><code>[&lt;host&gt;]</code> <code>[&lt;port&gt;]</code> <code>[-c|--color &lt;default|white|yellow|green|red|lime|aqua|blue|invert-white|invert-yellow|invert-red|invert-purple|invert-aqua|invert-green&gt;]</code> <code>[-it|--iterative]</code> <code>[-p|--password &lt;value&gt;]</code> <code>[-r|--remember]</code> <code>[-rd|--remember-days &lt;value&gt;]</code> <code>[-s|--secure]</code> <code>[-u|--username &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>login-color</code></td>
		<td><code>[&lt;default|white|yellow|green|red|lime|aqua|blue|invert-white|invert-yellow|invert-red|invert-purple|invert-aqua|invert-green&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>logout</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>security-audits</code></td>
		<td><code>[-a|--asc]</code> <code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>start</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>version</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>working-hours</code></td>
		<td><code>[&lt;calendar&gt;]</code></td>
	</tr>
</table>
<br/>

### trace
<table>
	<tr>
		<td width="200px"><code>count</code></td>
		<td><code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>exception</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-a|--asc]</code> <code>[-f|--from &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code> <code>[-l|--level &lt;value&gt;]</code> <code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code> <code>[-t|--to &lt;&quot;dd/MM/yyyy H:mm:ss&gt;&quot;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>prop</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
</table>
<br/>

### trigger
<table>
	<tr>
		<td width="200px"><code>cronexpr</code></td>
		<td><code>&lt;expression&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>data</code></td>
		<td><code>&lt;id&gt;</code> <code>&lt;put|remove&gt;</code> <code>[&lt;key&gt;]</code> <code>[&lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;id&gt;</code> <code>[-q|--quiet]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>&lt;job id&gt;</code> <code>[-q|--quiet]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>pause</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>paused</code></td>
		<td></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>resume</code></td>
		<td><code>&lt;id&gt;</code></td>
	</tr>
</table>
<br/>

### user
<table>
	<tr>
		<td width="200px"><code>add</code></td>
		<td><code>[-e|--email &lt;value&gt;]</code> <code>[-f|--firstname &lt;value&gt;]</code> <code>[-l|--lastname &lt;value&gt;]</code> <code>[-p|--phone-number &lt;value&gt;]</code> <code>[-u|--username &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>exclude</code></td>
		<td><code>[&lt;username&gt;]</code> <code>[&lt;group name&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>get-role</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>join</code></td>
		<td><code>[&lt;username&gt;]</code> <code>[&lt;group name&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>ls|list</code></td>
		<td><code>[-pn|--page-number &lt;value&gt;]</code> <code>[-ps|--page-size &lt;value&gt;]</code></td>
	</tr>
	<tr>
		<td width="200px"><code>remove|delete</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>reset-password</code></td>
		<td><code>&lt;name&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>set-password</code></td>
		<td><code>&lt;name&gt;</code> <code>&lt;password&gt;</code></td>
	</tr>
	<tr>
		<td width="200px"><code>update</code></td>
		<td><code>&lt;name&gt;</code> <code>&lt;property name&gt;</code> <code>&lt;value&gt;</code></td>
	</tr>
</table>
<br/>

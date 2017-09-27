<h2>Configure iTerm2 with RubyMine Hotkeys</h2>

<p style=""><strong>1. iTerm2 Preferences -&gt; Profiles -&gt; Keys</strong></p>

<ol style="">
	<li><span style="line-height: 19.6px;">Remove entry for &lt;Alt + Left&gt;</span></li>
	<li>Remove entry for &lt;Alt + Right&gt;</li>
	<li>Set 'Left option key acts as' to '+Esc'</li>
</ol>

<p style="">NOTE: The above&nbsp;steps&nbsp;are necessary to allow the &lt;Alt + Left/Right&gt; shortcuts to work.</p>

<p style=""><strong>2. iTerm2&nbsp;Preferences -&gt; Keys -&gt;&nbsp;Global Shortcut Keys&nbsp;</strong></p>

<p style="">Add the following shortcuts:</p>

<table style="">
	<tbody>
		<tr>
			<td><strong>Description</strong></td>
			<td><strong>Keyboard Shortcut</strong></td>
			<td><strong>Action</strong></td>
			<td><strong>Code</strong></td>
		</tr>
		<tr>
			<td>Delete line</td>
			<td>Cmd + Delete</td>
			<td>Send Hex Code</td>
			<td>0x15</td>
		</tr>
		<tr>
			<td>Delete word</td>
			<td>Alt + Delete</td>
			<td>Send Hex Code</td>
			<td>0x17</td>
		</tr>
		<tr>
			<td>Move to beginning of line</td>
			<td>Cmd + Left</td>
			<td>Send Hex Code</td>
			<td>0x01</td>
		</tr>
		<tr>
			<td>Move to end of line</td>
			<td>Cmd + Right</td>
			<td>Send Hex Code</td>
			<td>0x05</td>
		</tr>
		<tr>
			<td>Move one word left</td>
			<td>Alt + Left</td>
			<td>Send Escape Sequence</td>
			<td>b</td>
		</tr>
		<tr>
			<td>Move one word right</td>
			<td>Alt + Right</td>
			<td>Send Escape Sequence</td>
			<td>f<br>
			&nbsp;</td>
		</tr>
	</tbody>
</table>
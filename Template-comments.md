It's a bad idea to comment html inside template files. 
The reason is that the velocity template engine is not configured to ignore html comments. It will parse and transport code that was meant to be ignored.

Any function call inside html commented code will still execute and you don't generally want that.

    	<tr>
    		<td style="width: 120px">Start Date</td>
    <!-- 	<td>$insert.control("startDate")</td> -->
    		<td colspan=2>$insert.control("startDate")</td>
    	</tr>

Will be parsed as 

    <tr>
        <td style="width: 120px">Start Date</td>
    <!--    <td><span id="ctrl_c1.content.c1.c0.grpGeneral.startDate">
                <input type="hidden" name="fld_c1.content.c1.c0.grpGeneral.startDate.0" value="1406332800000">
                    <input xIsEmpty="false" xListenKeyCode="0" type="text" class="ui-widget ui-widget-content j-inputbox" size="20"
                        name="datepicker_fld_c1.content.c1.c0.grpGeneral.startDate.0" id="c1.content.c1.c0.grpGeneral.startDate"
                        value="1406332800000" /></span></td> -->
			<td colspan="2">[control 'startDate' already rendered!]</td>
	</tr>

Velocity defines it's own syntax for comments

    ## single line comment

Or if you want t comment a whole block, use `#*` and `*#`
 
    #*
     multi
     line
     comment
    *#

Now, if we have 

    	<tr>
    		<td style="width: 120px">Start Date</td>
    ## 		<td>$insert.control("startDate")</td> 
    		<td colspan=2>$insert.control("startDate")</td>
    	</tr>

The commented code never gets parsed and we will get the expected output

    <tr>
        <td style="width: 120px">Start Date</td>
        <td colspan="2"><span id="ctrl_c1.content.c1.c0.grpGeneral.startDate">
                <input type="hidden" name="fld_c1.content.c1.c0.grpGeneral.startDate.0" value="1406332800000">
                    <input xIsEmpty="false" xListenKeyCode="0" type="text" class="ui-widget ui-widget-content j-inputbox" size="20"
                        name="datepicker_fld_c1.content.c1.c0.grpGeneral.startDate.0" id="c1.content.c1.c0.grpGeneral.startDate"
                        value="1406332800000" /></span></td>
	</tr>

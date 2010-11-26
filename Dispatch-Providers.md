Dispatch Providers Capability Matrix
====================================

The following list captures the existing services that can dispatch a command to multiple hosts.

The list was derived from: http://www.devco.net/archives/2010/08/28/effective_adhoc_commands_in_clusters.php

<table style="width:100%">
  <tr>
    <th>Capability</th>
    <th>pssh</th>
    <th>mcollective</th>
    <th>chef knife ssh</th>
    <th>controltier</th>
  </tr>
  <tr>
    <td>Host List Consumption</td>
    <td>Command line argument (-h reads a file, -H takes an argument.)</td>
    <td></td>
    <td>Consumed from a chef server based on a QUERY and a datamodelf</td>
    <td>Consumes resources.xml directly</td>
  </tr>
  <tr>
    <td>Command Consumption</td>
    <td>Passed as an argument, like ssh.</td>
    <td/>
    <td>SSH style command arguments</td>
    <td>Job spec, passed as an argument, script file</td>
  <tr>
    <td>Output Consumption</td>
    <td>-o and -e.  stdout/stdin are placed into two files labeled by hostname.</td>
    <td/>
    <td/>
    <td>Output is placed into a jobs/rundeck/group/name/log output file.</td>
  </tr>
  <tr>
    <td>Specify Parallism</td>
    <td>-p</td>
    <td/>
    <td>-C concurrency NUMBER</td>
    <td>Dispatch thread count option</td>
  </tr>
  <tr>
    <td>Failover</td>
    <td>Keep going</td>
    <td/>
    <td/>
    <td>Keep going or fail on error</td>
  </tr>
</table>
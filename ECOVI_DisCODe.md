##
Next: [1.1: Sequence viewer](ECOVI_Tutorial1_Task1) 

# ECOVI: DisCODe GUI

In this tutorial you will learn how to run and stop DisCODe tasks with the use of DisCODe GUI

## The structure of directories
The most important directories (from the ECOVI tutorials point of view) are presented as the structure below.

| %ICON{folder}% *home* | |
| %ICON{dot_ur}% %ICON{folder}% _[username]_ | your home directory |
| %ICON{empty}%%ICON{dot_udr}% %ICON{folder}% *DisCODe* | base directory contining the DisCODe sources |
| %ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *DCL* | base directory of all DCLs (component libraries) |
| %ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *ecovi* | |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_udr}% %ICON{folder}% *tasks* | directory containing ecovi-related tasks |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *data* | directory containing ecovi-related datasets |


## Running the DisCODe GUI

To start the DisCODe GUI process please execute the following commands.

```
cd DisCODe
source setenv.sh <span>set environment variables, paths, etc.</span>
discode_gui <span>shows the DisCODe GUI</span>
```

If succesfull, DisCODe GUI will be displayed. <br \>
![](img/gui.jpg)

## Running the selected task
Press the spawn button.<br \>
![](img/spawn.jpg)

Type the task name (in form of DCL_NAME:TASK_NAME, e.g. <b>ecovi:t1/SequenceViewer</b>) in the editbox.<br \>
![](img/task_name.jpg)


Press the spawn button once again.

If performed correctly, a confirm popup will appear. Close it and the GUI will generate widgets adequate for the loaded task.<br \>
![](img/exemplarty_task.jpg)


## Stopping the task
To terminate the running task simply press the "off" button located in the upper left cofner of the DisCODe GUI.

![](img/terminate.jpg)

##
Next: [1.1: Sequence viewer](ECOVI_Tutorial1_Task1) 


<script type="text/javascript">
$.each($('.terminal'), function() {
    var lines = $(this).html().split('\n');
    var i = 0;
    var output = "";
    $.each(lines, function(){
        line = String(this);
        if (line) {
            if (line.substring(0, 1) == '-') {
                output += "<span class=\"bash-output\">" + line.substring(1) + "</span>\n";
            } else {
                output += "<span class=\"codeline\">" + line + "</span>\n";
            }
        }
    });

    $(this).html(output);
});

</script>






#Overview

If you use the transmitter driver to control your switches, this driver could be a nice add on.
The Switch measurement driver count save the time series of a switch. 

#Setup

#Configuration

To configure the switch measurment driver, you have to add the following to your [things.config](https://github.com/ulfa/horst/wiki/things.config).

```erlang
{thing,"Switch_Measurement",
     [{type,actor},
      {ets,true},
      {driver,{switch_measurement_driver,handle_msg},[{data,[]}]},
      {activ,false},
      {timer,0},
      {database,[]},
      {description,"Switch Measurement"}]},
```

In your [messages.config](https://github.com/ulfa/horst/wiki/messages.config) you have to configure
the switch_measurement_driver and which messages it will receive.

Example:

```erlang
{{switch_measurement_driver,"default"}, [{<<"leni@ua-TA880GB">>,<<"transmitter_433_resource">>,<<"default">>},
```

#Screenshot

Here is a screenshot from the swtich measurement resource.

![switch measurement ](https://lh3.googleusercontent.com/e4o3TvzZeC1Tae1SCdLi98yU4fOpLWhUwgvSbok6mp4=w243-h205-p-no)


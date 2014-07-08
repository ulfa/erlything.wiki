Rule:

fun(Pid, Name, Body) ->
             case Body of
                "off" -> ok;
                "on" -> sensor:send([], Name, "on"),        
                             sensor:send_after(Pid, Name, 20000, "off");
                 _ -> ok
              end
end.
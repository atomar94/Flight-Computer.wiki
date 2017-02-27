## Fueling

To send messages to the fueling controller the **to** field must always be "fueling", lower case, no quotes.

#### get-all

returns a http msg of all the valves that this computer is connected to.

example:

    to: fueling
    dest: <ignored>
    payload: get-all

#### is-open

Is a valve open?

    to: fueling
    dest: valve_name
    payload: is-open

#### open

    to: fueling
    dest: valve_name
    payload: open













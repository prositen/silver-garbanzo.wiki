# Parameter Values

## Read parameter default value
    ${parameter-default}
    ${parameter:-default} # Used when parameter is declared but null
    
## Set parameter value if missing
    ${parameter=default}
    ${parameter:=default} # Used when parameter is declared but null
    
## If parameter is set, use value, else use null
    ${parameter+value}
    ${parameter:+value} # Used when parameter is declared but null
    
## If parameter is set, use it, else print error message and abort script
    ${parameter?error_message)
    ${parameter:?error_message}

# DEBUG logging

see [debug documentation](https://www.npmjs.com/package/debug)

## options

#### options

console DEBUG=opcuaIIoT:{option},opcuaIIoT:{option},...
 
 * core
    * core:details 
    * core:special
 * connector
    * connector:details
    * connector:nodeopcua
 * inject
    * inject:details
 * browser
    * browser:details
 * filter
    * filter:details
 * listener
    * listener:details
    * listener:subscribe
        * listener:subscribe:details
    * listener:event
        * listener:event:details
 * client
    * client:details
    * client:read
        * client:read:details
    * client:write
        * client:write:details
 * server
    * server:details
    * server:nodeopcua
    * server:ISA95
        * server:ISA95:details
 * response
    * response:details

#### verbose examples

    DEBUG=opcuaIIoT:client:*,opcuaIIoT:connector,opcuaIIoT:browser,opcuaIIoT:listener:*,opcuaIIoT:server node-red -v

    DEBUG=opcuaIIoT:client*,opcuaIIoT:client:read*,opcauaIIoT:connector* node-red -v
    
    DEBUG=opcuaIIoT:client*,opcuaIIoT:listener*,opcauaIIoT:connector node-red -v

    DEBUG=opcuaIIoT:filter node-red

    DEBUG=opcuaIIoT:connector* node-red

#### moderate examples

    DEBUG=opcuaIIoT:client,opcuaIIoT:client:read,opcuaIIoT:client:write,opcuaIIoT:connector,opcuaIIoT:server node-red

    DEBUG=opcuaIIoT:client,opcuaIIoT:client:read,opcauaIIoT:connector node-red

    DEBUG=opcuaIIoT:client,opcuaIIoT:client:read,opcuaIIoT:listener,opcuaIIoT:listener:subscribe,opcauaIIoT:connector node-red

    DEBUG=opcuaIIoT:filter node-red

    DEBUG=opcuaIIoT:connector node-red
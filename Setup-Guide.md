## How to install
* Download this repo
* Copy and paste `bcc-crypt` folder to `resources/bcc-crypt`
* Add `ensure bcc-crypt` to your `server.cfg` file
* Now you are ready to get coding!

## How to Setup Code

Add the following to the top of your server.lua
```lua
crypt = exports['bcc-crypt'].install()
```

You are now ready to use the crypt library

## Basic Usage

You can now utilize any of the encryption or hashing functions.

Example:

```lua
---- Encryption ----

local rc4 = nil
RegisterCommand("rc4:e", function(source, args, rawCommand)
    rc4 = crypt.rc4.encrypt('thisisakey', args[1])
    print(rc4)
end)

RegisterCommand("rc4:d", function(source, args, rawCommand)
    print(crypt.rc4.decrypt('thisisakey', rc4))
end)

local b64 = nil
RegisterCommand("b64:e", function(source, args, rawCommand)
    b64 = crypt.base64.encrypt(args[1])
    print(b64)
end)

RegisterCommand("b64:d", function(source, args, rawCommand)
    print(crypt.base64.decrypt(b64))
end)

---- HASHING -----

-- Generate a unique id
RegisterCommand("uuid", function(source, args, rawCommand)
    print(crypt.uuid4())
end)


-- Generate an md5 hash
RegisterCommand("md5", function(source, args, rawCommand)
    print(crypt.sha.md5(args[1]))
end)

-- Generate an sha1 hash
RegisterCommand("sha1", function(source, args, rawCommand)
    print(crypt.sha.sha1(args[1]))
end)
```



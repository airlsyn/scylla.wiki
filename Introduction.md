Welcome to the scylla wiki!


*Note: scylla only support python3.6*

```
cd py36
.venv/bin/pip install scylla
```

if the follow error occur during installation,

```
/usr/include/dispatch/object.h:143:15: error: expected identifier or '(' before '^' token
     typedef void (^dispatch_block_t)(void);
                   ^
    /usr/include/dispatch/object.h:362:3: error: unknown type name 'dispatch_block_t'
       dispatch_block_t notification_block);
       ^
```

only fix `/usr/include/Availability.h` and `/usr/include/dispatch/dispatch.h` as the following:

- In `/usr/include/Availability.h`, change `#elif defined(__MAC_OS_X_VERSION_MIN_REQUIRED)` to `#elif defined(__MAC_OS_X_VERSION_MIN_REQUIRED) && defined(__clang__)`
- In `/usr/include/dispatch/dispatch.h`, change `typedef void (^dispatch_block_t)(void);` to 
```
#ifdef __clang__
typedef void (^dispatch_block_t)(void);
#else
typedef void* dispatch_block_t;
#endif
```

# ftp-server api


### set.url(url)


set the url of the ftp proxy server, the ftp-proxy server proxies http requests to ftp requests
so ftp can be used in the browser

```

  ftp.set.url('https://localhost:3000');

```

### set.auth(password)


set the password for the ftp proxy server


```
        
  ftp.set.auth('my-auth-password');
        
```


### set.ftp.host

set the ftp host value


```

  ftp.set.ftp.host('192.168.8.159');

```

### set.ftp.port


set the ftp port

```
  
  ftp.set.ftp.port(2222);
        
```

### set.ftp.user

set the ftp user

```

  ftp.set.ftp.user('adam');
        
```


### set.ftp.pass

alias set.ftp.password


set the ftp password

```

  ftp.set.ftp.pass('12345678');

```        

### set.ftp.base

some ftp servers, ( x-plore on android dont allow listing the root directory )

this value is then applied before the path of all subsequent requests

```

  ftp.set.ftp.base('/Internal shared storage/');

```


### set.ftp.secure

use the secure ftp protocol

```

  ftp.set.ftp.secure(true);
        
```








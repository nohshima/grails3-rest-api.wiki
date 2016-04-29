# Grails3 REST API サンプル

##. Grails Install
 
https://grails.org/download.html から grails-3.1.6.zip をダウンロードして適当に展開、Path を通しておく。

##. Create App

```
$ grails create-app greeting
```

##. Create Domain Class

```
$ cd greeting
$ grails
grails> create-domain-class Greeting
```

greeging/grails-app/domain/greeting/Greeting.groovy ができるので、以下のように編集

```
package greeting

import grails.rest.Resource

@Resource(uri='/greetings')
class Greeting {

    String message
    
    static constraints = {
    }
}
```

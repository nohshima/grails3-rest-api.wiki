##. Grails Install
 
https://grails.org/download.html から grails-3.1.6.zip をダウンロードして適当に展開、Path を通しておく。

##. Create App

```
$ grails create-app greeting --profile rest-api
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

class Greeting {

    String message
    
    static constraints = {
    }
}
```

###. Create Controller

```
$ cd greeting
$ grails
grails> create-controller Greeting
```

greeging/grails-app/controllers/greeting/GreetingController.groovy ができるので、以下のように編集

__参考 https://github.com/rahulsom/swaggydoc__

```
package greeting

import grails.rest.RestfulController
import com.github.rahulsom.swaggydoc.*
import com.wordnik.swagger.annotations.*

@Api(value = "geeting api", description = "get greeting api")
class GreetingController extends RestfulController<Greeting> {
    static responseFormats = ['json', 'xml']
    GreetingController() {
        super(Greeting)
    }
    
    @Override @SwaggyList
    def index() {
        super.index()
    }
    
    @Override @SwaggyShow
    def show() {
        super.show()
    }
    
    @Override @SwaggySave
    def save() {
        super.save()
    }
    
    @Override @SwaggyUpdate
    def update() {
        super.update()
    }
    
    @Override @SwaggyDelete
    def delete() {
        super.delete()
    }
    
    @Override @SwaggyPatch
    def patch() {
        super.patch()
    }
}
```

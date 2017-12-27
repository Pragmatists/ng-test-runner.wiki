In contrast to *stubbing* HTTP requests, `ng-test-runner` allows to *fake* http request to server.
To know difference between *stubs*, *fakes* and *mocks* visit [Test Doubles – Fakes, Mocks and Stubs](https://blog.pragmatists.com/test-doubles-fakes-mocks-and-stubs-1a7491dfa3da) or [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).

By default HTTP communication is synchronous, as for most of the cases you don't need/want to include temporal dependencies in your tests. This saves you from writing obscure `tick()`. 
However, you can switch to asynchronous mode, if you feel you need to simulate network latency, for more complicated scenarios (ex. testing spinner). 

<!--
Thanks to that we can test real http communication inside our tests without flushing anything since we have our local fake server.
-->
## Initialization

### http([config])

#### Config:
*respondImmediately*: boolean - `false` enables [async mode](https://github.com/Pragmatists/angular-test-runner/wiki/Server#aysnc-mode); default : `true`

*autoRespond*: boolean - `true` - respond immadietally, `false` - respond after; default : `true` 

*respondAfter*: number - response will be returned after x miliseconds, it demands disabled `autoRespond`; default : `10`

```typescript
import {http, Server} from "ng-test-runner";

let server: Server;

beforeEach(() => {
    server = http();
});

afterEach(() => {
    server.stop();
});
```

# Creating fake

### methodName(url, handler)
Creates fake server function for url. Possible method names : `get`, `put`, `post`, `delete`

### Parameters
| Argument      | Type               | Description  |
| ------------- |:------------------:|:------------------------------------------------------------:|
| url      | string, RegExp          | url or regexp to match http requests                      |
| handler  | function([Request](https://github.com/Pragmatists/ng-test-runner/wiki/Server#request))  |   function which will be call after matching http request |

### Example
```typescript
import test, {http, Server, expectThat} from "ng-test-runner";
import {Http, HttpModule, Response} from "@angular/http";
import 'rxjs/add/operator/map';
import {Component, NgModule} from "@angular/core";


@Component({
    selector: 'my-component',
    template: `
        <div class="greeting">{{message}}</div>
    `
})
class MyComponent {

    message = 'initial';

    constructor(http: Http) {
        http.get('/greeting')
            .map((res: Response) => res.json())
            .subscribe(response => this.message = response.message);
    }
}

@NgModule({
    declarations: [MyComponent],
    imports: [HttpModule]
})
class MyModule {
}

it('responds with specific code', function () {

    // given:
    const server = http();
    const app = test(MyModule);
    server.get('/greeting', req => {
        req.sendJson({
            message: 'Hello from server!'
        });
    });

    // when:
   const comp = app.run(MyComponent);

    comp.verify(
        expectThat.textOf('.greeting').isEqualTo('Hello from server!')
    );
});
```

## stop()
Reset all created fakes.

# Async mode
`server` object allows to turn on async mode where waiting requests are resolving only in case of performing `server.respond` action.

### Example:
```typescript
import test, {expectThat, http} from "ng-test-runner";
import {Http, HttpModule, Response} from "@angular/http";
import "rxjs/add/operator/map";
import {Component, NgModule} from "@angular/core";


@Component({
    selector: 'my-component',
    template: `
        <div class="greeting">{{message}}</div>
    `
})
class MyComponent {

    message: string;

    constructor(http: Http) {
        this.message = 'Waiting for server response!';
        http.get('/greeting')
            .map((res: Response) => res.json())
            .subscribe(response => this.message = 'Hello from server!');
    }
}

@NgModule({
    declarations: [MyComponent],
    imports: [HttpModule]
})
class MyModule {
}

it('resolves request after respond()', function () {

    // given:
    const server = http({autoRespond: true, respondImmediately: false});
    const app = test(MyModule);
    server.get('/greeting', req => req.sendStatus(200));

    // when:
    const comp = app.run(MyComponent);

    comp.verify(
        expectThat.textOf('.greeting').isEqualTo('Waiting for server response!')
    );

    comp.perform(
        server.respond
    );

    comp.verify(
        expectThat.textOf('.greeting').isEqualTo('Hello from server!')
    );
});
```

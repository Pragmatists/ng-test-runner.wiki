In contrast to *stubbing* HTTP requests, `ng-test-runner` allows to *fake* http request to server.
To know difference between *stubs*, *fakes* and *mocks* visit [Test Doubles – Fakes, Mocks and Stubs](https://blog.pragmatists.com/test-doubles-fakes-mocks-and-stubs-1a7491dfa3da) or [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).

By default HTTP communication is synchronous, as for most of the cases you don't need/want to include temporal dependencies in your tests. This saves you from writing obscure `tick()`. 
However, you can switch to asynchronous mode, if you feel you need to simulate network latency, for more complicated scenarios (ex. testing spinner). 

<!--
Thanks to that we can test real http communication inside our tests without flushing anything since we have our local fake server.
-->
## Initialization

### test.http([config])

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
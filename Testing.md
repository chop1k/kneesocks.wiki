Our test system base on end 2 end (e2e) test as main tests, and unit tests as secondary tests. Our unit tests testing only small code that rarely changes.

There are reasons for this:
- Kneesocks changes very often, fixing unit tests for every changed file will cost too much time.
- E2e tests the end result, which will not change. So, e2e tests will not need to be changed every time the code changes.
- Write e2e tests is easier than writing unit tests for each file and class, it costs much less time and not that boring.

## How it works?

Our e2e tests consists of `3` programs which run simultaneously:
- Kneesocks socks server with appropriate configuration.

Kneesocks socks server is the server that will be tested.

- Test server.

Test server is just tcp/udp server that will send pictures in response from request. Each connection or packet will be relayed by socks server (except testing `bind` command).

There are `3` types of picture, all with different size:
- `1` - The biggest picture with size `35.4MB` for testing big data transfers.
- `2` - Picture with middle size `94.5KB` for testing middle data transfers.
- `3` - Picture with small size `14KB` for testing small data transfers.

After transferring the picture stand compares hash of actual picture and transferred picture.

- E2e tests stand.

E2e test stand compares actual responses from server with expected responses, also it compares hash of received pictures.

**NOTE**: We not using docker during tests, so you will need to build binaries yourself.

## How to start the test server?

## How to execute e2e tests?

## How to execute unit tests?
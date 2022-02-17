Our test system base on end 2 end (e2e) test as main tests, and unit tests as secondary tests. Our unit tests testing only small code that rarely changes.

There are reasons for this:
- Kneesocks changes very often, fixing unit tests for every changed file will cost too much time.
- E2e tests the end result, which will not change. So, e2e tests will not need to be changed every time the code changes.
- Write e2e tests is easier than writing unit tests for each file and class, it costs much less time and not that boring.

## How it works?

## How to start the test server?

## How to execute e2e tests?

## How to execute unit tests?
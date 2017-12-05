maintained since v0.2.0 

## v0.2.0

* codechef practice problems can also be viewed now. 
  - separate functions implemented as Codechef has no API for practice 
* submit to codechef practice section if contest not live (over).
  - a prompt asks for submitting to practice if contest not running. [#15](https://github.com/termicoder/termicoder/issues/30)

## v0.2.1

* critical resource leak flaw resolved. [#30](https://github.com/termicoder/termicoder/issues/30)
  - the termicoder test command though checked for timeout and gave right results for TLE, didn't actually closed the user programs and resulted in unusable state on infinite loop due to high CPU/Memory usage.
* metadata updated. support for python 2 dropped.
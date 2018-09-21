* Deterministic:
  * Run this Right Now (system)
    * TimeSpan WithDelay = 0
  * Run this for request on endpoint X
    * ForTargetPattern = "/bob/*"
  * Run every (repeating)
    * TimeSpan? Every
  * Run after (initial delay)
    * TimeSpan WithDelay > 0
  * Run Every (interval if repeating)
    * TimeSpan? WithInterval
  * Run X times
    * Int? UntilCount
  * Run until XX:XX
    * TimeSpan? UntilElapsed
* Chaos:
  * Systemwide
    * RandomSystemwideEvent (add CPU/Memory/Freeze)
      * WithDelay  = (random)
      * ForTargetPattern = null
      * WithInterval = (random)
      * UntilCount = null
      * UntilElapsed = <depends>
  * Request
    * Per Action * With Random Deterministic Parameters
      * Range of Values?
      * Where would the pool come from?
    * OnEveryRequest * vary action
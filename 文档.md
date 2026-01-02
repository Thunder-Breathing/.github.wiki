# 1. print log
```
#include "tech/qwerlog.h"
qwer::log::info("name={}", name);
```
# 2. get nano seconds
```
#include "tech/utils.h"
auto ts = qwer::tech::get_nanosecond_timestamp()
```
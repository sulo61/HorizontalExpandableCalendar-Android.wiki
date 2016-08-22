- init view (month/week)
```
file: java/.../common/Config.java
line: 14 | private static final ViewPagerType INIT_VIEW;

set ViewPagerType.MONTH for month view, and ViewPagerType.WEEK for week view

example: 
private static final ViewPagerType INIT_VIEW = ViewPagerType.MONTH;
```

- init date
```
file: java/.../common/Config.java
line: 17 | public static final DateTime INIT_DATE

set init date (where calendar should be set after opening)

example:
public static final DateTime INIT_DATE = new DateTime(); // today
```

- time range
```
file: java/.../common/Config.java
line: 15 | private static final int RANGE_MONTHS_BEFORE_INIT
line: 16 | private static final int RANGE_MONTHS_AFTER_INIT

set range in months before and after INIT_DATE, values in Integer

example:
private static final int RANGE_MONTHS_BEFORE_INIT = 1;
private static final int RANGE_MONTHS_AFTER_INIT = 3;
```

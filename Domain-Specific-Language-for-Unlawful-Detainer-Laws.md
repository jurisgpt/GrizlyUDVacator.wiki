# California Unlawful Detainer (UD) Laws: Key Rules & Automation Guide

This document summarizes California eviction laws, focusing on statutory deadlines, court procedures, and Domain-Specific Language (DSL) rules for modeling timelines in code.

---

## **Key Changes from AB 2347 (Effective Jan 1, 2025)**
| Change                  | Code Section       | Deadline Type      | Impact                                  |
|-------------------------|--------------------|--------------------|-----------------------------------------|
| Tenant Response Time    | CCP § 1167        | 10 **court days**  | Doubled from 5 days; more defense prep  |
| Motion Hearings         | AB 2347           | 7 **court days**   | Faster hearings for demurrers/motions   |
| Discovery Cutoff        | CCP § 2024.040    | 5 **court days**   | Discovery ends 5 court days pre-trial   |

---

## **Court Days vs. Calendar Days**

### **Court Days**  
Exclude weekends, Sundays, and judicial holidays. Used for:  
1. Tenant responses to UD complaints (`CCP § 1167`).  
2. Hearings on motions/demurrers (`AB 2347`).  
3. Discovery deadlines (`CCP § 2024.040(b)(1)`).  

### **Calendar Days**  
Include all days (extend deadlines if they fall on non-court days). Used for:  
1. Landlord notices (3-day pay-or-quit, `CCP § 1161`).  
2. Termination notices (30/60 days, `Civ. Code §§ 1946, 1946.1`).  
3. Post-foreclosure evictions (`CCP § 1161a`).  

---

## **DSL Rules for Automation**  
Model deadlines and procedures programmatically.

### **1. Time Calculations**  
```python
from datetime import datetime, timedelta
from holidays import US

class CaliforniaHolidays(US):
    def _populate(self, year):
        super()._populate(year)
        # Add CA-specific judicial holidays here

def add_court_days(start_date: datetime, days: int) -> datetime:
    current = start_date
    added_days = 0
    while added_days < days:
        current += timedelta(days=1)
        if current.weekday() < 5 and current not in CaliforniaHolidays():
            added_days += 1
    return current
## Condition
``` java
Pune_Voltage < 747 && Pune_Solapur_line_is_open && Solapur_Voltage < 785
```
#### Suggestion
Take Solapur_Pune_765 line into service

## Condition
``` java
Pune_Voltage < 747 && Pune_Solapur_line_in_service && Pune_BR_in_service
```
#### Suggestion
OUT BR at Pune_765

## Condition
``` java
Pune_Voltage > 735 && Pune_Solapur_line_is_open && Solapur_Voltage > 785 && Solapur_LR_is_open
```
#### Suggestion
If off_peak_hour; suggest("Keep monitoring")

Else; suggest("OUT Solapur_LR")



Настройте протокол основного дерева

i. Корнем дерева должен выступать Switch01
Вариант реализации:
Switch01: 

ovs-vsctl set bridge SW1-HQ stp_enable=true
Задаём приоритет для Bridge SW1-HQ в 16384, т.к. по условиям задания он должен быть корневым:
ovs−vsctl set bridge SW1-HQ other_config:stp-priority=16384
Проверяем:

Switch02:

ovs-vsctl set bridge SW2-HQ stp_enable=true
ovs−vsctl set bridge SW2-HQ other_config:stp-priority=24576
Проверяем:


 

Switch03:
 
ovs-vsctl set bridge SW3-HQ stp_enable=true
Задаём приоритет для Bridge SW3-HQ в 28672, т.к. по условиям задания SW1-HQ должен быть корневым:
ovs−vsctl set bridge SW3-HQ other_config:stp-priority=2867
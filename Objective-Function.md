## Objective Function

This section explains in more detail the composition of the objective function that the matching algorithm tries to maximize.

### Definitions

First, some common definitions:

_I<sub>G</sub>_ : Index of group IDs  
_I<sub>S</sub>_ : Index of student IDs  
_G = { G<sub>i</sub> | i &isin; I<sub>G</sub> }_ : Set of groups  
_S = { S<sub>i</sub> | i &isin; I<sub>S</sub> }_ : Set of students  
_K<sup>\*</sup>_ : Set of all skills  
_K<sup>g</sup>_ : Set of global skills (per course)  
_K = { K<sub>i</sub> | i &isin; I<sub>G</sub> }_ : Set of skills per group  
_M = { M<sub>sk</sub> | s &isin; I<sub>S</sub>, k &isin; K<sup>\*</sup> }_ : Skill matrix (sparse)  
_P = { P<sub>sg</sub> | s &isin; I<sub>S</sub>, g &isin; I<sub>G</sub> }_ : Preference matrix (sparse)


### Components

#### Maximally Diverse

![maxDiverse = \sum_{i \in I_G} \sum_{s' \in G_i} \sum_{s'' \in G_i} \sum_{k \in K^g \cup K_i} | M_{s'}_k - M_{s''}_k |](http://mathurl.com/nh4qtl6.png)

#### Evenly Skilled

![C = \big\{ \min_{i \in I_G} \max_{s \in G_i} M_s_k | k \in K^* \big\}](http://mathurl.com/p9dn49b.png)

![evenlySkilled = \big( \min_{k \in K^*} C_k \big) \sum_{k \in K^*} C_k](http://mathurl.com/ocrb4c4.png)

#### Friends and Foes

![F_{s'}_{s''} = \begin{cases} -w' & \text{if s'' is a foe of s'} \\ 0 & \text{if s' doesn't care about s''} \\ +w' & \text{if s'' is a friend of s'} \end{cases}](http://mathurl.com/q6odefs.png)  
where w' is the local weight of student s' on this criterion.

![friendsFoes = \sum_{i \in I_G} \sum_{s' \in G_i} \sum_{s'' \in G_i} F_{s'}_{s''}](http://mathurl.com/ocxoyna.png)

#### Group Preferences

![groupPrefs = \sum_{i \in I_G} \sum_{s \in G_i} w P_s_i](http://mathurl.com/pul2lrw.png)  
where w is the local weight of student s on this criterion.
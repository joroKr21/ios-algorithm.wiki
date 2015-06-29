## Objective Function

This section explains in more detail the composition of the objective function that the matching algorithm tries to maximize.

### Definitions

First, some common definitions:

- _I<sub>G</sub>_ : Index of group IDs
- _I<sub>S</sub>_ : Index of student IDs
- _G = { G<sub>i</sub> | i &isin; I<sub>G</sub> }_ : Set of groups
- _S = { S<sub>i</sub> | i &isin; I<sub>S</sub> }_ : Set of students
- _K<sup>\*</sup>_ : Set of all skills
- _K<sup>g</sup> &sube; K<sup>\*</sup>_ : Set of global skills (per course)
- _K = { K<sub>i</sub> | i &isin; I<sub>G</sub>, K<sub>i</sub> &sube; K<sup>\*</sup> }_ : Set of skills per group
- _M = { M<sub>sk</sub> | s &isin; I<sub>S</sub>, k &isin; K<sup>\*</sup> }_ : Skill matrix (sparse)
- _P = { P<sub>sg</sub> | s &isin; I<sub>S</sub>, g &isin; I<sub>G</sub> }_ : Preference matrix (sparse)


### Components

So far we have the following components to the objective function out of the box. More can be added later on. Every component is calculated separately over the current assignment, and then the values are combined into a total score, by multiplying them with the global weights provided in the algorithm configuration. A global weight of 0 will turn off the respective criterion altogether.

Note that some criteria are global (i.e. calculated over the whole assignment) whereas others are local (calculated per student and summed up). The objective function is well defined only when a single global criterion is used. On the other hand, local criteria allow for specifying fine grained per student weights to improve the performance of the solver.

* ##### Maximally Diverse (global)

    Optimizes for groups with maximal diversity with respect to available skills. The assumption here is that knowledge sharing between peers improves with increasing difference in experience and expertise across subjects. Note that this is a global criteria. Only one of those should be used at a time.

    ![maxDiverse = \sum_{i \in I_G} \sum_{s' \in G_i} \sum_{s'' \in G_i} \sum_{k \in K^g \cup K_i} | M_{s'}_k - M_{s''}_k |](http://mathurl.com/nh4qtl6.png)

* ##### Evenly Skilled (global)

    Optimizes for groups with evenly distributed skills. The assumption here is, that in order to maximize the learning objective, all relevant skills in the groups need to be well represented. In this way, students are likely to pick up the skills that the course was designed to convey. Note that this is a global criteria. Only one of those should be used at a time.

    ![C = \big\{ \min_{i \in I_G} \max_{s \in G_i} M_s_k | k \in K^* \big\}](http://mathurl.com/p9dn49b.png)

    ![evenlySkilled = \big( \min_{k \in K^*} C_k \big) \sum_{k \in K^*} C_k](http://mathurl.com/ocrb4c4.png)

* ##### Friends and Foes (local)

    We also want to allow students to specify friends, with which they would like to be in the same group. For completeness, we show the formula that works for friends and foes, but the algorithm doesn't expose the foes functionality. This is a local criterion, so per student weights are supported.

    ![F_{s'}_{s''} = \begin{cases} -w' & \text{if s'' is a foe of s'} \\ 0 & \text{if s' doesn't care about s''} \\ +w' & \text{if s'' is a friend of s'} \end{cases}](http://mathurl.com/q6odefs.png)  
where _w'_ is the local weight of student _s'_ on this criterion.

    ![friendsFoes = \sum_{i \in I_G} \sum_{s' \in G_i} \sum_{s'' \in G_i} F_{s'}_{s''}](http://mathurl.com/ocxoyna.png)

* ##### Group Preferences (local)

    One of the classic optimization criteria for solving the assignment problem is letting students express their preferences for a group. In this implementation, we also consider this factor, but it's not a strict requirement to have stable pairs. Also, we opted for a weighted map of preferences instead of an ordered list for more flexibility. In this setup, stable pairs don't make sense any more. Note that this is a local criterion, so per student weights are supported.

    ![groupPrefs = \sum_{i \in I_G} \sum_{s \in G_i} w P_s_i](http://mathurl.com/pul2lrw.png)  
where _w_ is the local weight of student _s_ on this criterion.
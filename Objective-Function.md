## Objective Function

This section explains in more detail the composition of the objective function that the matching algorithm tries to maximize.

### Definitions

First, some common definitions:

I<sub>G</sub> : Index of group IDs  
I<sub>S</sub> : Index of student IDs  
G = {G<sub>i</sub> | i &isin; I<sub>G</sub>} : Set of groups  
S = {S<sub>i</sub> | i &isin; I<sub>S</sub>} : Set of students  
K<sup>\*</sup> : Set of all skills  
K<sup>g</sup> : Set of global skills (per course)  
K = {K<sub>i</sub> | i &isin; I<sub>G</sub>} : Set of skills per group  
M = {M<sub>sk</sub> | s &isin; I<sub>S</sub>, k &isin; K<sup>\*</sup>} : Skill matrix

### Components

#### Maximally Diverse

![maxDiverse = \sum_{i \in I_G} \sum_{s' \in G_i} \sum_{s'' \in G_i}  \sum_{k \in K^g \cup K_i} | M_{s'}_k - M_{s''}_k |](http://www.sciweavers.org/tex2img.php?eq=maxDiverse%20%3D%20%5Csum_%7Bi%20%5Cin%20I_G%7D%20%5Csum_%7Bs%27%20%5Cin%20G_i%7D%20%5Csum_%7Bs%27%27%20%5Cin%20G_i%7D%20%20%5Csum_%7Bk%20%5Cin%20K%5Eg%20%5Ccup%20K_i%7D%20%7C%20M_%7Bs%27%7D_k%20-%20M_%7Bs%27%27%7D_k%20%7C%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

#### Evenly Skilled

![C = \big\{\min_{i \in I_G} \max_{s \in G_i} M_s_k | k \in K^*\big\}](http://www.sciweavers.org/tex2img.php?eq=C%20%3D%20%5Cbig%5C%7B%5Cmin_%7Bi%20%5Cin%20I_G%7D%20%5Cmax_%7Bs%20%5Cin%20G_i%7D%20M_s_k%20%7C%20k%20%5Cin%20K%5E%2A%5Cbig%5C%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

![evenlySkilled = \big(\min_{k \in K^*} C_k\big) \sum_{k \in K^*} C_k](http://www.sciweavers.org/tex2img.php?eq=evenlySkilled%20%3D%20%20%20%5Cbig%28%5Cmin_%7Bk%20%5Cin%20K%5E%2A%7D%20C_k%5Cbig%29%20%5Csum_%7Bk%20%5Cin%20K%5E%2A%7D%20C_k%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

#### Friends and Foes


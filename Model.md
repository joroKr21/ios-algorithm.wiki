## Model

In this section we describe the data schema of the algorithm. Most of the input is immutable as the actual assignment is based only on references. The data has a hierarchical structure. Each instance of the algorithm deals with one course at a time, and each course is a separate run of the solver.

### Course

Each course contains students, groups and some global settings. Here is its abstract data type:

```scala
type Course {
  def id: Long // unique course/job ID
  def settings: Settings // global settings for the algorithm
  def endpoints: Endpoints // endpoints for posting back the result
  def students: List[Student] // all participants in the course
  def groups: List[Group] // all available project groups
  def skills: Set[String] // skills that are considered for the whole course
}
```

![formula](http://www.sciweavers.org/tex2img.php?eq=maxDiverse%20%3D%20%20%5Csum_%7Bi%20%5Cin%20I_G%7D%20%5Csum_%7Bs%27%20%5Cin%20G_i%7D%20%5Csum_%7Bs%27%27%20%5Cin%20G_i%7D%20%20%5Csum_%7Bk%20%5Cin%20K%20%5Ccup%20K_i%7D%20%7C%20M_%7Bs%27%7D_k%20-%20M_%7Bs%27%27%7D_k%20%7C&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
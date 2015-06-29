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
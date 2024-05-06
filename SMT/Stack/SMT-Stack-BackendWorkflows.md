# Backend workflows

## GT vs Orchestration

There's two main worfklows for the backend depending on which model code is targeted for transpiling: stencils (a.k.a GridTools, a.k.a `GT`) and full program optimizer (a.k.a `orchestration`).

The `orchestration` workflows _wraps_ the `GT` workflow and extend transpiling to the python code in-between the stencils.

_GridTools (GT) workflow_
![GridTools workflow from model code](./SMT/Stack/img/Workflow__GT_vs_Orch-GT.png)

_Orchestreation workflow_
![Orchestration workflow from model code](./SMT/Stack/img/Workflow__GT_vs_Orch-Orchestration.png)

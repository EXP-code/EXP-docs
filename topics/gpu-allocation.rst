GPU allocation and task binding
===============================

A CUDA-enabled EXP run uses one GPU per MPI rank. Slurm allocates GPUs to the
job and can bind a subset to each task. EXP chooses a CUDA device from the
list visible to the launched rank. CUDA ordinals start at zero within that
list, so several ranks can all report ordinal zero while using different
physical GPUs. `Slurm GPU scheduling <https://slurm.schedmd.com/gres.html>`__
· `CUDA device
enumeration <https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html>`__

.. attention::

   The GPU allocation selection described here is available in the EXP
   `devel` branch only!  You will need to ``git checkout devel`` and
   recompile to use this feature.
   

Choose an assignment mode
-------------------------

Set ``gpu_assignment`` in the existing ``Global`` block of your EXP YAML file.

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Mode
     - Device selection
   * - ``auto`` (default)
     - Uses ordinal zero when exactly one GPU is visible. With multiple
       visible GPUs, a rank is eligible if its node-local index is less than
       the larger of its visible GPU count and ``ngpus``. Eligible ranks
       select by node-local index modulo the visible GPU count.
   * - ``task``
     - Uses ``gpu_ordinal`` within each rank's visible list. The ordinal
       defaults to zero and must be visible to every rank. EXP warns if
       ranks on the same node select the same GPU UUID.
   * - ``node``
     - Requires all ranks on each node to see the same GPUs in the same
       order. EXP assigns one GPU per rank by node-local index. Set
       ``gpu_allow_sharing: true`` to allow round-robin sharing when there
       are more ranks than GPUs.

``ngpus`` controls the legacy cutoff in ``auto``. In ``node`` mode, use
``gpu_allow_sharing`` to opt into sharing. For a CPU-only run, set
``use_cuda: false``. With CUDA enabled, every EXP rank needs a visible GPU.

One GPU per Slurm task
----------------------

Use ``task`` mode when Slurm gives each task its own GPU. With eight tasks,
the following request allocates eight GPUs across the nodes Slurm selects.

.. code:: bash

   #!/bin/bash
   #SBATCH --ntasks=8
   #SBATCH --gpus-per-task=1
   #SBATCH --cpus-per-task=1

   srun --gpus-per-task=1 exp --config run.yml

Add these keys to the configuration.

.. code:: yaml

   Global:
     use_cuda: true
     gpu_assignment: task

Expect ``[0/1]`` on every rank. Check that the selected UUIDs are distinct
among ranks on the same node. If you allocate two GPUs per task and want each
rank to use the second GPU in its visible list, set ``gpu_ordinal: 1``. EXP
still uses one GPU per rank.

Two GPUs per node
-----------------

Use ``node`` mode when all ranks on each node see the same allocated GPU pool.
This job starts two ranks on each of three nodes and assigns a distinct GPU to
each rank.

.. code:: bash

   #!/bin/bash
   #SBATCH --nodes=3
   #SBATCH --ntasks=6
   #SBATCH --ntasks-per-node=2
   #SBATCH --cpus-per-task=4
   #SBATCH --gres=gpu:2

   srun --gpu-bind=none exp --config run.yml

.. code:: yaml

   Global:
     use_cuda: true
     gpu_assignment: node
     nthrds: 4

Expect ``[0/2]`` and ``[1/2]`` on each node. To place four ranks on each node
with the same two GPUs per node, request twelve tasks and four tasks per node,
then add ``gpu_allow_sharing: true`` to the ``Global`` block. Node-local ranks
0 and 2 use ordinal 0, while ranks 1 and 3 use ordinal 1.

Add your site's partition, time limit and other required options to the
examples. If your site uses a different MPI launcher, use the site's launch
command and verify GPU visibility inside the launched ranks. CPU allocation
and affinity can affect task placement and Slurm's GPU binding. Set EXP's
``nthrds`` to match the CPU resources you intend each rank to use.

Check startup diagnostics
-------------------------

Search the job log for ``CUDA assignment``. Each line identifies the host,
rank, node-local rank, visible device count, ``CUDA_VISIBLE_DEVICES``,
assignment mode, selected ordinal and GPU UUID. The subsequent
``setting CUDA device`` line reports the ordinal and visible count as
``[ordinal/count]``.

If ``node`` mode reports different ordered GPU lists, check the job step's
binding. For intentional per-task GPU binding, select ``task`` mode. If
``task`` mode reports an invalid ordinal, check the visible count on the
failing rank and select an ordinal valid for every rank.

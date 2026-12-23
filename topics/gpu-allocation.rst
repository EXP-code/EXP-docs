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
   

Running on an unknown allocation
--------------------------------

Use the same configuration whether the scheduler places the job on one
node or several. Add these settings to the existing global block.

.. code:: yaml

   Global:
     use_cuda: true
     gpu_assignment: auto
     gpu_allow_sharing: false

On each node, ranks exchange their visible GPU UUIDs in CUDA ordinal order.
EXP looks for a distinct GPU for each rank, respecting the devices the
launcher made visible. It can revise earlier choices. For example, if rank
0 sees A and B and rank 1 sees only A, EXP assigns B to rank 0 and A to
rank 1. Different nodes can have different numbers of GPUs and ranks.

By default, ``auto`` stops the job if any node cannot assign a distinct GPU
to each local rank. Multiple ranks can run on the same node as long as
each has its own GPU.

Set ``gpu_allow_sharing: true`` to allow multiple ranks to use the same GPU.
EXP then prefers unused GPUs and balances rank counts as visibility permits.
With four ranks seeing the same two GPUs in the
same order, the selected ordinals are 0, 1, 0, 1. Sharing does not reserve
GPU memory for each rank.

Remove ``ngpus`` from older configurations. EXP no longer accepts this key.
Request GPUs through the scheduler. EXP cannot use a GPU hidden from a
rank or change the number of MPI ranks. Every CUDA rank must see at least
one GPU, even with sharing enabled. For CPU runs use ``use_cuda: false``.

Choose an assignment mode
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Mode
     - Device selection
   * - ``auto`` (default)
     - Matches ranks to visible GPU UUIDs independently on each node.
       Requires distinct GPUs unless sharing is explicitly enabled.
   * - ``task``
     - Uses ``gpu_ordinal`` within each rank's visible list. The ordinal
       defaults to zero and must be visible to every rank. EXP warns if
       ranks on the same node select the same GPU UUID.
   * - ``node`` (deprecated)
     - Alias for ``auto`` for backward compatibility. Rank 0 prints a
       migration warning. Replace ``gpu_assignment: node`` with
       ``gpu_assignment: auto``. EXP no longer requires identical GPU
       lists or ordering across ranks.

Both examples below work with ``auto``. Choose ``task`` only to force a
particular ordinal. It warns
about duplicate selections even when sharing is disabled and does not
redistribute ranks.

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

Use ``auto`` mode when all ranks on each node see the same allocated GPU pool.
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
     gpu_assignment: auto
     nthrds: 4

Expect ``[0/2]`` and ``[1/2]`` on each node. To place four ranks on each node
with the same two GPUs per node, request twelve tasks and four tasks per node.
Set ``gpu_allow_sharing: true`` in ``Global``. Node-local ranks 0 and 2 use ordinal 0, while ranks 1 and 3 use ordinal 1.

Add your site's partition, time limit and other required options to the
examples. If your site uses a different MPI launcher, use the site's launch
command and verify GPU visibility inside the launched ranks. CPU allocation
and affinity can affect task placement and Slurm's GPU binding. Set EXP's
``nthrds`` to match the CPU resources you intend each rank to use.

Check startup diagnostics
-------------------------

Look for ``CUDA placement`` once per node. The summary groups MPI ranks
by selected GPU UUID and goes to standard error if any GPU is
shared. Each shared GPU has a ``WARNING`` with the number and IDs of its
MPI ranks. If sharing is unexpected, check the launcher's GPU binding.

Search the job log for ``CUDA assignment``. Each line identifies the host,
rank, node-local rank, visible device count, ``CUDA_VISIBLE_DEVICES``,
assignment mode, selected ordinal and GPU UUID. The subsequent
``setting CUDA device`` line reports the ordinal and visible count as
``[ordinal/count]``.

If ``task`` mode reports an invalid ordinal, check the visible count on the
failing rank and select an ordinal valid for every rank.

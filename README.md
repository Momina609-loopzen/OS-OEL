OS Lab - Open Ended Practice Lab (submission folder)

OS_Lab_Open_Ended_Report.docx / .pdf   Full report (title page, Tasks 1-7, Section 9)
logs/                task1.log ... task6.log   script(1) logs of the terminal sessions
                     (task4.log = run of scheduler.py, task5.log = disks/mounts, task6.log = processes)
screenshots/         terminal screenshots used in the report (named taskN_<subtask>.png)
task4_scheduling/    scheduler.py (FCFS + non-preemptive SJF calculator), scheduler_output.txt,
                     and the six Gantt charts (Sets A, B, C for FCFS and SJF)
Project_Hub_final/   the Project_Hub workspace exactly as it was left after Task 3

Environment: Ubuntu 24.04 Linux VM, bash, user "student" (sudo).
Task 3: the user "alice" and group "DevTeam" were created for the exercise.
Task 5: the VM root disk has no partitions/labels/UUIDs, so a 300 MB loop-device practice disk
(3 partitions: ext4, ext3, ext2) was created, inspected and cleaned up again.
Run the scheduler yourself:  python3 task4_scheduling/scheduler.py [A|B|C]

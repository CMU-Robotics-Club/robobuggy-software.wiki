The following flowchart outlines the process of the bridge between software and firmware. It translates the output from the bnyahaj serial, which is the custom link and becomes interpreted from host_comm, to ros topics and vice versa. We performs reading (from Bnya Serial) and writing (from Ros Topics) on different python threads, so be careful of multithreading synchronizaiton issues.

![ROS 2 Bynyahaj Flowchart (2)](https://github.com/user-attachments/assets/5e163ec7-5c46-46f0-a646-a745cdcb98c2)


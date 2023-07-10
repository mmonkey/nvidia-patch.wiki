# Adding patch to Unraid to allow more than 3 sessions at the same time.

1. If running, shutdown containers that are using the Nvidia GPU.
2. Install `CA User Scripts` app in Unraid.
3. Goto Settings -> User Scripts
4. Click "Add New Script" and name it something like "Unlock Nvidia"
5. Click on the script and select "Edit", then paste in:
    ```bash
    #!/bin/bash
    wget https://raw.githubusercontent.com/mmonkey/nvidia-patch/master/patch.sh
    chmod +x ./patch.sh
    ./patch.sh
    ```
6. Schedule the script to run "At Startup of Array" and click "Apply", and also click "Run Script" to initialize it for the first time.
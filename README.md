# Deep Reinforcement Learning Lab Assignment 1

Team 90 · BITS Pilani WILP

| Part | Notebook | Submission filename |
| --- | --- | --- |
| Multi-armed bandit | [Team90–MAB.ipynb](Team90%E2%80%93MAB.ipynb) | Team90–MAB.pdf |
| Dynamic programming | [Team90–DP.ipynb](Team90%E2%80%93DP.ipynb) | Team90–DP.pdf |

Each notebook contains the code, dependency-install cell, dataset path, and results for its part. See the [assignment handout](DRL_Lab_Assignment_1_Prayogshala.pdf) for the submission requirements.

## Run in Prayogshala

1. Sign in with BITS SSO and open the VM assigned to the course. [Prayogshala portal](https://prayogshala.bits-pilani.ac.in/)
2. Clone the repository from a terminal on the VM.

   ~~~sh
   git lfs install
   git clone https://github.com/ashwanisinghel/bits-drl-assignment-1.git
   cd bits-drl-assignment-1
   git lfs pull
   ~~~

   If Git LFS is unavailable, clone with ordinary Git. The MAB notebook checks for the LFS pointer and downloads the 87 MB fraud CSV directly from GitHub when needed. If the VM cannot reach GitHub, place the official CSV at `dataset/fraudDataset.csv`.
3. Open either notebook in the lab's Jupyter environment. Choose a Python kernel that allows package installs, then select **Restart Kernel and Run All**. Repeat for the other notebook.
4. Check the execution timestamp and VM identifier at the top of each notebook. The code reads `PRAYOGSHALA_VM_ID` or `VM_ID` from the environment when available and labels the OS hostname when it uses that fallback. If the portal displays a separate identifier that the kernel does not have, set `PRAYOGSHALA_VM_ID` in the environment that launches Jupyter and rerun the notebooks.

## Add evidence and export

1. Capture timestamped screenshots for each part. Include the VM identifier, execution timestamp, and representative results across the screenshots.
2. Crop the outer browser address bar before sharing or embedding a screenshot. Save the cropped copies under `prayogshala evidence/submission/<roll-number>/` as `Team90-MAB.png` and `Team90-DP.png`. For additional images, add a suffix such as `-01` before the file extension. Keep full-window originals outside the submission subfolder.
3. Rerun the final code cell under **Prayogshala evidence** in each notebook to embed its screenshots, then save both notebooks with their outputs.
4. Export each notebook to PDF from Jupyter. If the PDF option is unavailable, export to HTML, open it in a browser, and use **Print → Save as PDF**. Open both PDFs and check that the code, results, figures, and evidence are visible before uploading them.

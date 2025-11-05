## Getting Started

> Note that for the Nvidia Nsight Graphics to work, the app must at least launch and not crash. If the app crashes because of the buffer misalignment, the Nsight Graphics will likely not even launch.

* Download and install [Nvidia Nsight Graphics](https://developer.nvidia.com/nsight-graphics)
* Build Dev or Release target of the Cybercity

## Take a Snapshot

* Launch the Nsight Graphics App.
* Create a new Project or Choose a Default one
* Double-click the project, and in the Launch settings, point it to the binary, and click Launch

<img width="548" height="613" alt="Screenshot 2025-11-05 011424" src="https://github.com/user-attachments/assets/466aaf85-976f-4f6e-9586-c721d1b286ba" />

* Wait for a good frame, and click "Capture"
* Next, start the debugger with Live Replay On
* Terminate the app if prompted, not to mess around

<img width="947" height="792" alt="Screenshot 2025-11-05 011714" src="https://github.com/user-attachments/assets/030f2e0f-58b4-4ff0-928c-ffe6b8be81eb" />

## Inspecting Resources

* Navigate to vkQueueSubmit and find the draw call
* Inspect stages and resources of your liking

<img width="1270" height="793" alt="Screenshot 2025-11-05 012444" src="https://github.com/user-attachments/assets/81675e85-40af-44a6-a3fd-3bc1ac9c640c" />

# Lentil-Seeds
Lentil Seed DEtection and Quanttative and Qualitative Parameter Analysis


MANUAL

This manual will guide you through setting up and running the Lentil Phenotyping Pipeline on any Windows or Mac computer using only the CPU.
________________________________________
User Manual: Lentil Phenotyping GUI
1. Prerequisites (Preparation)
Before running the code, you need to install Python and the necessary "helper" libraries.
A. Install Python
1.	Download Python (Version 3.9 or higher) from python.org.
2.	Crucial: During installation, check the box that says "Add Python to PATH".
B. Install Required Libraries
Open your Command Prompt (Windows) or Terminal (Mac) and copy-paste the following command. This installs all the AI and data processing tools:
Bash
pip install opencv-python numpy pandas torch torchvision ultralytics scipy
________________________________________
2. File Organization
For the program to work smoothly, organize your files into three clear areas:
1.	Raw Images Folder: Put all your .jpg or .png lentil photos here.
2.	Models Folder: Put your two AI files here:
o	best.pt (The YOLO detector)
o	seed_qualitative_classifier_final.pth (The ResNet classifier)
3.	Output Folder: Create an empty folder where you want your reports and enhanced images to be saved.
________________________________________
3. Running the Program
1.	Copy the Python code provided in the previous message and save it as a file named lentil_app.py.
2.	Right-click the file and select "Run with Python", or type this in your command prompt:
Bash
python lentil_app.py
________________________________________
4. Using the GUI (Step-by-Step)
Once the window opens, follow these steps:
Step 1: Name Your Project
•	Output Folder Name: Type a name for this specific run (e.g., Trial_Batch_01). A folder with this name will be created inside your save location.
•	CSV File Prefix: Type the starting name for your Excel/CSV reports (e.g., Lentil_Data).
Step 2: Select Your Paths
Click the "SELECT FOLDERS & START" button. The program will ask you to select folders in this exact order:
1.	Select Raw Images: Navigate to your folder of lentil photos.
2.	Select Models: Navigate to the folder containing your .pt and .pth files.
3.	Select Save Location: Navigate to where you want the final results to appear.
Step 3: Wait for Processing
The progress bar will move as the AI analyzes each image. The status label will show you which file is currently being processed. On a standard CPU, each image usually takes 5–10 seconds depending on the number of seeds.
________________________________________
5. Understanding the Results
Once complete, go to your save location. You will see a new folder containing:
Folder Name	Description
1_Enhanced_Images	High-contrast "Blue Background" versions of your photos used for analysis.
2_Visual_Results	Photos with colored masks and boxes drawn around every detected seed.
3_Seed_Crops	Individual folders for every image, containing tiny cropped pictures of every single seed.
4_Reports	Contains the 6 CSV Reports (Individual and Batch levels for Shape, Color, and Measurements).
________________________________________
Troubleshooting (Common Issues)
•	"Models not found" Error: Ensure your model files are named exactly best.pt and seed_qualitative_classifier_final.pth.
•	Program is slow: AI models are heavy. Ensure no other large programs (like Photoshop or Video Editors) are running in the background to free up CPU power.
•	No seeds detected: Ensure your raw images are well-lit and the seeds are not overlapping too much.

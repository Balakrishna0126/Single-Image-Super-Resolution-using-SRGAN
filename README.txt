UBID Final Project - Image Super-Resolution using SRGAN

Student Name: Balakrishna Reddy Dudda  
UB ID: 50560464

Project Contents:
1. /Report/UBID final_report.pdf  - Detailed project report (5–7 pages)  
2. /Video/video.mp4               - 5-minute presentation with voice-over  
3. /Code/run.sh                   - Shell script to execute code (loads and trains model)

Instructions to Run the Code:
- Place the DIV2K dataset in the expected folder paths:
  - HR Images: /input/images/Div2k_dataset/DIV2K_train_HR/
  - LR Images: /working/data/train_LR/
- Open run.sh to review training and evaluation commands.
- The script calls train_srgan_model() and test_srgan_model()

Output:
- Results are saved in /working/outputs/results/
- Visuals and metrics (PSNR, SSIM) are generated automatically

Dependencies:
- Python 3.x  
- PyTorch, torchvision  
- OpenCV, matplotlib, numpy

Submitted for: CSE 573 - Computer Vision & Image Processing
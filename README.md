# Object_detection_custom
#  Object Detection for Road Safety using Custom YOLO Models

This project demonstrates a **YOLO-inspired object detection system** trained on a **custom road safety dataset**.  
The goal was to detect road safety-related objects (vehicles, pedestrians, traffic elements) and evaluate performance across **YOLOv8–YOLOv12** models.  

---

##  Project Overview
- Built and trained a **YOLO-inspired object detection model** using **PyTorch**.  
- Utilized a **custom-labeled road safety dataset** for training and evaluation.  
- Compared detection performance across **YOLOv8–YOLOv12** versions.  
- Visualized predictions with **bounding boxes** for improved interpretability.  

---

## 📊 Results
- Achieved accurate object localization on the custom dataset.  
- Benchmarked results across YOLOv8–YOLOv12 using **precision, recall, and mAP**.  
- Model showed strong generalization for real-world road safety detection tasks.  

Example Prediction:  
![Object Detection Example]([example.png](https://www.kaggle.com/datasets/ansumanpujari/object-detection-and-image-captioning))  

---

##  Tech Stack
- **Frameworks & Libraries:** PyTorch, Ultralytics YOLO  
- **Data & Visualization:** OpenCV, Matplotlib  
- **Development Environment:** Google Colab  
- **Languages:** Python  

---

Due to dataset and model weight sizes, the complete workflow is hosted on **Google Colab**.  

 [Open the Colab Notebook]((https://colab.research.google.com/drive/1SGmEwNAfzA1_Hjl4t2Lepg3K2JRHH_oj))  



##  Future Improvements
- Aiming to expand dataset with **more diverse traffic scenarios** (different weather, lighting).  
- Aiming to experiment with **lightweight YOLO variants** for real-time inference on edge devices.  
- Deploy the trained model using **FastAPI + Streamlit** for a live demo.  

---

##  Author
**Ansuman Pujari**  
- GitHub: [ansuman24mas10013](https://github.com/ansuman24mas10013)  
- LinkedIn: [Ansuman Pujari](https://www.linkedin.com/in/ansuman-pujari-107273251/)
- Kaggle:  ().

---
*Note: Dataset and trained model weights are not hosted on this repository due to size constraints.  
Please use the linked Colab notebook for full training and inference pipeline.*  

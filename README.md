# Assignment 2: Semi-Supervised and Self-Supervised Learning for Construction Waste Detection

**Author:** ⭐Most Rabeya Begum ⭐  
**Course:** Mechin learning 
**Institution:** East west university

---

## Experiment Overview

This experiment compared a supervised baseline **YOLOv11s** with:
- **Semi-supervised learning:** Pseudo-labeling
- **Self-supervised learning:** SimCLR and MoCo v2  

The task focused on **construction waste object detection**, where labeled data is costly and limited.

---

## Key Findings

- The supervised YOLOv11s baseline achieved strong performance with full labeled data, confirming the effectiveness of supervised learning when annotations are abundant.
- Pseudo-labeling successfully leveraged unlabeled data using a teacher–student framework. With only **50% labeled data**, the model maintained or improved performance by generating high-confidence pseudo-labels.
- A confidence threshold of **0.6** effectively filtered noisy predictions.
- SimCLR learned robust visual representations through contrastive learning without any labels, making it suitable for scarce-annotation scenarios.
- MoCo v2 improved stability and memory efficiency using a momentum encoder and a queue of negative samples, enabling training with smaller batch sizes.

---

## 12. Conclusion

This assignment successfully implemented and compared **semi-supervised** and **self-supervised** learning approaches for construction waste object detection.  
Pseudo-labeling demonstrated how unlabeled data can be effectively exploited using a teacher–student framework, while **SimCLR** and **MoCo v2** showed that contrastive representation learning can extract meaningful visual features without annotations.  

The experiments confirm that modern SSL and Self-SL techniques can significantly reduce annotation requirements while maintaining competitive detection performance. These approaches are especially valuable for real-world computer vision applications where labeled data is expensive or scarce.

---

## 13. References

1. Ultralytics YOLOv11 – https://github.com/ultralytics/ultralytics  
2. Lee, D. H. (2013). *Pseudo-Label: The Simple and Efficient Semi-Supervised Learning Method*. ICML Workshop.  
3. Chen, T., et al. (2020). *SimCLR*. ICML.  
4. Chen, X., et al. (2020). *MoCo v2*. arXiv:2003.04297.  
5. He, K., et al. (2020). *Momentum Contrast*. CVPR.  
6. Paszke, A., et al. (2019). *PyTorch*. NeurIPS.  
7. Jaiswal, A., et al. (2021). *Survey on Contrastive SSL*. Technologies.  
8. Chapelle, O., et al. (2006). *Semi-Supervised Learning*. MIT Press.  
9. He, K., et al. (2016). *ResNet*. CVPR.  
10. Cubuk, E. D., et al. (2020). *RandAugment*. CVPRW.

---

## ✅ Assignment 2 Deliverable Checklist

All requirements successfully met ✔️

# Model ağırlıkları — Soru 2
Ağırlıklar boyut nedeniyle depoya konmadı.

- 2A YOLO11n (ilk çalıştırma): [Google Drive klasörü](https://drive.google.com/drive/folders/1_hT4Ehi2OYIGAZ7mQpIrZ3U9qZELJpb8)
- 2A YOLO11n, 2B Faster R-CNN, 2D Mask R-CNN × 3 tohum (tam çalışma): [Google Drive klasörü](https://drive.google.com/drive/folders/1jcHXWo_B2gNsJFv65wgxuWQxcKHAjPcd)
- 2C: SAM 2.1 Hiera-Tiny eğitilmeden kullanıldı; defter `sam2.1_t.pt` dosyasını Ultralytics'ten indirir. Kutuları 2A ağırlıkları verir.

Başlangıç ağırlıkları: Ultralytics `yolo11n.pt`, TorchVision COCO `fasterrcnn_resnet50_fpn` ve `maskrcnn_resnet50_fpn`.

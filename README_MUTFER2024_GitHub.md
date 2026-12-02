# MUTFER2024 (Preprocessed 32x32 Grayscale NPZ)

Preprocessed subset/packaged version of the **MUTFER2024** facial emotion recognition dataset for educational use in *Introduction to AI (2026 Fall) Term Project*.

## Original Source & Attribution

- **Dataset:** MUTFER2024 (Version 2)
- **Authors:** Rogerant Tshibangu, Jules Tapamo (Mangosuthu University of Technology)
- **Source URL:** https://data.mendeley.com/datasets/vxtwysdsjw/2
- **DOI:** `10.17632/vxtwysdsjw.2`
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Modifications Made

Starting from the original `MUTFER2024.zip` (13,032 JPEG images across 7 emotion folders):

1. **Exact duplicate removal (SHA-256 on raw file bytes):**
   - Removed **5,424** byte-identical duplicate images within the same emotion class.
   - Removed **121** cross-class conflicting duplicate groups (**587** files total) where the exact same image appeared under two or more different emotion labels.
   - Corrupted/unreadable images: **0**.
   - Resulting clean unique dataset size: **7,021** images.
2. **Image standardization:**
   - Applied EXIF orientation correction.
   - Resized to `32 x 32` pixels (`HighQualityBicubic`) and converted to 8-bit grayscale (`0.299*R + 0.587*G + 0.114*B`).
3. **Packaging (`mutfer2024_gray32.npz`):**
   - Compressed NumPy archive (`allow_pickle=False` compatible) with:
     - `X`: shape `(7021, 32, 32)`, dtype `uint8`
     - `y`: shape `(7021,)`, dtype `int64` (`0..6`)
     - `classes`: shape `(7,)`, dtype `<U9` (`['Angry', 'Disgusted', 'Fearful', 'Happy', 'Neutral', 'Sad', 'Surprised']`)

## Class Distribution (Cleaned)

| Label ID | Class | Count | Share |
|---:|---|---:|---:|
| 0 | Angry | 963 | 13.7% |
| 1 | Disgusted | 904 | 12.9% |
| 2 | Fearful | 878 | 12.5% |
| 3 | Happy | 1,249 | 17.8% |
| 4 | Neutral | 1,051 | 15.0% |
| 5 | Sad | 975 | 13.9% |
| 6 | Surprised | 1,001 | 14.3% |
| | **Total** | **7,021** | **100.0%** |

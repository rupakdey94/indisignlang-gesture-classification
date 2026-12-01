# IndiSignLang | Indian Sign Language Gesture Classification

**Rupak Kumar Dey · DataMites PRAICP-1000**

This project predicts individual Indian Sign Language letter gestures from still images. It compares a majority-class baseline, a linear SVM, and an RBF SVM. Both SVMs use histograms of oriented gradients (HOG) extracted from preprocessed images.

## Dataset and experiment

- The DataMites archive contains 4,972 JPEGs across 24 gesture folders under `Data/`. J and Z are absent.
- Images are converted to grayscale, resized and padded without stretching, and represented by normalized HOG features.
- Exact duplicates are checked before splitting. The experiment uses a seeded, stratified image-level train, validation, and test split.
- Model selection uses validation macro F1. The selected model is evaluated on the held-out test images.
- The archive does not supply signer or session IDs. The test split can contain different images of the same signer or session. Results describe image-level generalization for the supplied classes.

## Results on the supplied archive

All 4,972 JPEGs were readable. Removing one exact duplicate left 4,971 images: 3,479 training, 746 validation, and 746 test.

| Model | Validation accuracy | Validation macro F1 |
| --- | ---: | ---: |
| Majority baseline | 5.23% | 0.0041 |
| HOG + Linear SVM | 100.00% | 1.0000 |
| HOG + RBF SVM | 100.00% | 1.0000 |

The linear SVM was selected as the simpler model after both SVMs tied. It classified all 746 held-out test images correctly in this image-level split (100.00% accuracy, 1.0000 macro F1). Similar frames or images from the same signer may appear across splits. Evaluation on new signers or recordings would require a separate dataset or group identifiers.

## Run in Jupyter

1. Obtain `PRAICP-1000-IndiSignLang.zip` from the DataMites assignment. Place it beside the notebook or in a `data/` folder.
2. Open [IndiSignLang_Classification.ipynb](IndiSignLang_Classification.ipynb) in Jupyter with a Python 3 kernel.
3. Run the installation cell, then run the remaining cells in order. The ZIP is read directly.
4. Find validation scores, test metrics, the confusion matrix, and the saved model in `artifacts/`.
5. In the last code cell, set `NEW_IMAGE` to a compatible image path to try your own photo.

The assignment brief and source images are distributed separately by DataMites.

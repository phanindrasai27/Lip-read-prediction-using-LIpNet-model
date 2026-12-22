# Lip-read-prediction-using-LIpNet-model

A Streamlit page that reads a spoken sentence from a video by running the LipNet
model over the mouth frames.

## It does not run as shipped

`modelutil.load_model()` ends with

```python
model.load_weights(os.path.join('.', 'models', 'checkpoint'))
```

and this repository has no `models/` directory, so the page stops on a missing
checkpoint before it can predict. The weights are not in this repository.

Pretrained weights for this architecture are published in the MIT-licensed
LipNet repository by Muhammad Rizki A.R.M:
https://github.com/rizkiarm/LipNet/tree/master/evaluation/models
(`overlapped-weights368.h5` and `unseen-weights178.h5`). Those are HDF5 weight
files; this app expects a Keras checkpoint at `./models/checkpoint`, so they are
not drop-in. Pointing `load_weights` at an `.h5` file, or converting the weights
to a checkpoint, is the step that would make it run.

The page also calls `ffmpeg` to convert the uploaded video into `test_video.mp4`
in the working directory, so `ffmpeg` has to be on the PATH.

## Files

- `streamlitapp.py` - the page: upload a video, convert it, predict the sentence
- `modelutil.py` - the model definition and the weight load
- `utils.py` - video loading and label handling
- `LipNet.ipynb` - the training notebook
- `training_history.pkl` - the recorded training history, not the weights

## License

No license. The model code is not original: see `NOTICE`.

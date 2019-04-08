In order to train the model, images need to be extracted from the signals. To do this run the following command:

```$ python3 extract_heartbeats.py ```

This will create a directory called ```beat_wr_dir``` and save the extracted images there. The time it takes to run this script depends on the computation power available. The images of the hearbeats will be extracted into different folders according to their annotations.

Once done, we can move on to [training and testing](https://github.com/abdurmasood/Irregular-Heartbeat-Detection-using-ML/wiki/Training) the model.
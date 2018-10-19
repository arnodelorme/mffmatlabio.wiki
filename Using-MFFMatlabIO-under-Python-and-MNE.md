First install Octave on your computer. We recommend version 4.4 or later.
Second install the Oct2py plugin and MNE. The test below were performed using Python 3.6 but might also work on 2.7

```bash
pip install oct2py
pip install mne
```

Start Python and type the following

```python
# add necessary librairies
from oct2py import octave
import mne

# add the path to the mffmatlabio plugin
octave.addpath('/matlab/eeglab/plugins/mffmatlabio')

# you will need to replace this file name with your data file
EEG = octave.mff_import('sample_file.mff')

# create MNE structures
ch_names = res.chanlocs['labels'].tolist();
info = mne.create_info(ch_names=ch_names[0], sfreq=res.srate, ch_types='eeg')
raw = mne.io.RawArray(res.data, info)

# plot data
raw.plot(scalings={'eeg': 'auto'}, title='Data from MFFMatlabIO')
```


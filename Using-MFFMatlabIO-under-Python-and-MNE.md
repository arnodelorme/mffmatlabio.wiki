First install Octave on your computer. 

https://sccn.ucsd.edu/wiki/Running_EEGLAB_on_Octave



from oct2py import octave
octave.addpath('/data/philips/mffmatlabio')
res = octave.mff_import('/Users/arno/GoogleDrive/EGI/Net Station Files from EGI/Unprocessed Continuous/32 channels/NIA_333ms_HCGSN32_test01.mff')
ch_names = res.chanlocs['labels'].tolist();

info = mne.create_info(ch_names=ch_names[0], sfreq=res.srate, ch_types='eeg')
raw = mne.io.RawArray(res.data, info)
raw.plot(scalings={'eeg': 'auto'}, title='Data from MFFMatlabIO')
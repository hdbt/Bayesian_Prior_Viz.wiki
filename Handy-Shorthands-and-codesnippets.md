Linux: 

### Rename with regex the filenames. 
image_data_..._..._..._uniform.png -> uniform.png
`rename -v  's/^([^_]*_){5}//' image_*.png`

switch positions in filenames. `E.g. 12334_normal.png --> normal._12334.png` `rename -v -n^C's/^(.*?)_(.*\.)/_./'  *.png`

### preprocessing
Keras requires scipi for image transformation.
https://community.paperspace.com/t/scipy-installed-but-still-shows-import-scipy/1610
installment for ubuntu. notebook = terminal. Also reminder to reload all R-packages for correct import.

transparancy is a big problem for preprocessing the data i numpy! Results are black images. Same phenomena with converting images with imagemagick. dk why.

### remove transparancy of images recursively (through all folders)
`find . -name "*.png" -print0 | xargs -0 mogrify -alpha flatten`

### github 
[Github Authentification Token Usage](https://stackoverflow.com/questions/68775869/support-for-password-authentication-was-removed-please-use-a-personal-access-to)
Linux: 
Rename with regex the filenames. image_data_..._..._..._uniform.png -> uniform.png
`rename -v  's/^([^_]*_){5}//' image_*.png`

switch positions in filenames. `E.g. 12334_normal.png --> normal._12334.png` `rename -v -n^C's/^(.*?)_(.*\.)/_./'  *.png`
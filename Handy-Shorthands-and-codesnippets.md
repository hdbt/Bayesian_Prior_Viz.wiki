Linux: 
Rename with regex the filenames. image_data_..._..._..._uniform.png -> uniform.png
`rename -v  's/^([^_]*_){5}//' image_*.png`
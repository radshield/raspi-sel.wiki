# DNN
* weights, biases, inputs all shared
    * 1241.5s
    * 4.8GB
* weights & biases replicated, inputs shared
    * 31.23s
    * 14.5GB
* weights, biases, inputs all replicated
    * 31.71s
    * 14.5GB

# Encrypt
* key, input replicated
    * 48.87s
    * 48GB
* key replicated, input shared
    * 48.87s
    * 32GB
* key, input shared
    * 81.36s
    * 32GB

# Image Processing
* image, match shared
    * 2516s
    * 103MB
* image shared, match replicated
    * 1330s
    * 103MB
* image, match replicated
    * 1251s
    * 310MB

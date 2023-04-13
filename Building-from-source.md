# Build

It is recommend to build and compile using [https://www.docker.com/](Docker).

## Building with provided Docker image
Prerequisites:

[https://www.docker.com/](Docker)

> For windows environments install WSL2 ubuntu or debian and configure docker to use WSL2 backend.
![image](https://user-images.githubusercontent.com/11614325/231821853-54baa3f7-ef9e-4e12-b1f7-c9d1e312e372.png)

The following commands builds and compile in docker. Resulting output is copied to `./build`
```
docker build . -t wuw && \
CID=$(docker create wuw) && \
docker cp ${CID}:/app/build ./ && \
docker rm ${CID}
```

## Building from source with cmake
Prerequisites:

* cmake >= 3.8
* gcc >= 10.2.0

```
sudo apt install build-essential cmake git
```
Build with cmake, use: https://code.visualstudio.com/docs/cpp/cmake-linux

----
```
mkdir build
cd build
cmake ../
cmake --build .
```



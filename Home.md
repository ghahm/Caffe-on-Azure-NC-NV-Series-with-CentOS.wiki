# (1) 컴파일러 설치 (이미 설치된 경우 Skip)
**1. sudo yum group install "Development Tools"**

**2. sudo yum install cmake**

# (2) Prerequisites 설치 (이미 설치된 경우 Skip)
## (2.1) Caffe has several dependencies
**1. CUDA (Compute Unified Device Architecture)**  
CUDA ("Compute Unified Device Architecture", 쿠다)는 그래픽 처리 장치(GPU)에서 수행하는 (병렬 처리) 알고리즘을 C 프로그래밍 언어를 비롯한 산업 표준 언어를 사용하여 작성할 수 있도록 하는 GPGPU 기술  
* Installation : https://github.com/ghahm/Tensorflow-on-Azure-NC-NV-Series-with-CentOS/wiki 의 (3.2) 참조

**2. BLAS ( several implementations of this library : ATLAS / Intel MKL / OpenBLAS 중 선택)**  
The BLAS (Basic Linear Algebra Subprograms) are routines that provide standard building blocks for performing basic vector and matrix operations.
* OpenBLAS 설치  
(1) wget https://github.com/xianyi/OpenBLAS/zipball/master/openblas.zip  
(2) unzip openblas.zip  
(3) cd xianyi-OpenBLAS-bcfc298   
(4) sudo make all install  
(5) cd /opt/OpenBLAS/include (make install 실행 시, 별도로 디렉토리를 지정하지 않으면 /opt/OpenBLAS 디렉토리에 설치)  
(6) sudo cp include/*.h /usr/include  

* ATLAS 다운로드 (wget https://sourceforge.net/projects/math-atlas/files/Stable/3.10.3/atlas3.10.3.tar.bz2)

**3. Boost**  
Boost provides free peer-reviewed portable C++ source libraries.  
* Boost 설치  
(1) wget https://sourceforge.net/projects/boost/files/boost/1.63.0/boost_1_63_0.zip  
(2) unzip boost_1_63_0.zip  
(3) Boost를 home 디렉토리에서   
_./bootstrap.sh --prefix=path/to/installation/prefix_  
_./b2 install_

## (2.2) Optional dependencies:
**1. OpenCV >= 2.4 including 3.0**  

**2. IO libraries: lmdb, leveldb (note: leveldb requires snappy)**  

**3. cuDNN for GPU acceleration (v5)**  
* **cuDNN Caffe**: for fastest operation Caffe is accelerated by drop-in integration of NVIDIA cuDNN. To speed up your Caffe models, install cuDNN then uncomment the USE_CUDNN := 1 flag in Makefile.config when installing Caffe. Acceleration is automatic. The current version is cuDNN v5; older versions are supported in older Caffe.

# (3) 추가 라이브러리 설치 (CentOS /RHEL / Fedora용)  
**1. General dependencies**  
* sudo su  
* yum-config-manager --enable epel (Repository 업데이트)  
* sudo yum install protobuf-devel leveldb-devel snappy-devel opencv-devel boost-devel hdf5-devel 
* exit   

**2. Remaining dependencies, if not found**  
* glog를 설치할 디텍토리에서  
(1) wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/google-glog/glog-0.3.3.tar.gz  
(2) tar zxvf glog-0.3.3.tar.gz  
(3) cd glog-0.3.3  
(4) ./configure  
(5) sudo make install  

* gflags를 설치할 디텍토리에서  
(1) wget https://github.com/schuhschuh/gflags/archive/master.zip  
(2) unzip master.zip  
(3) cd gflags-master  
(4) mkdir build && cd build  
(5) export CXXFLAGS="-fPIC" && cmake .. && make VERBOSE=1  
(6) sudo make install  

* lmdb를 설치할 디텍토리에서  
(1) git clone https://github.com/LMDB/lmdb  
(2) cd lmdb/libraries/liblmdb  
(3) sudo su  
(4) make && make install  
(5) exit  

# (4) Caffe Compilation ( http://caffe.berkeleyvision.org/installation.html#compilation )  
**1. Installation**  
* Compilation with Make  
(1) wget https://github.com/BVLC/caffe/archive/master.zip  
(2) unzip master.zip  
(3) cd caffe-master  
(4) build 전, Makefile.config에서 set BLAS := open으로 수정 (원본은 atlas임)  
_그 밖에 필요한 경우, Makefile.config의 항목 수정 (예를 들어, cuDNN 관련 설정 등. 상세 내용은 위의 링크 참조)_  
(5) make all  
(6) make test  
(7) make runtest  
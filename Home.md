# Welcome to the opencv4_test wiki!

## How to install multiple version of OpenCV-x.x.x versions separately ? 

**Download OpenCV version that your program require from below link.**
**(includes OpenCV-4.x.x  OpenCV-43.x.x OpenCV-2.x.x)**





cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local/opencv-3.4.5 -DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.5/modules -DWITH_TBB=ON -DBUILD_opencv_python2=ON -DBUILD_opencv_python3=ON -DWITH_GTK_2_X=ON -DWITH_GTK_3_X=OFF -DWITH_V4L=ON -DINSTALL_C_EXAMPLES=OFF -DINSTALL_PYTHON_EXAMPLES=OFF -DBUILD_EXAMPLES=OFF -DWITH_QT=OFF -DWITH_OPENGL=ON -DWITH_VTK=ON -DENABLE_PRECOMPILED_HEADERS=OF -DBUILD_SHARED_LIBS=ON -DWITH_CUDA=OFF -DWITH_OPENCL=OFF -DBUILD_TESTS=OFF -DBUILD_opencv_ts=OFF -DBUILD_TESTS=OFF -DBUILD_opencv_dnn=OFF -DBUILD_opencv_dnns_easily_fooled=OFF -DBUILD_opencv_cnn_3dobj=OFF -DBUILD_opencv_aruco=ON -DBUILD_opencv_bgsegm=OFF -DBUILD_opencv_bioinspired=OFF -DBUILD_opencv_ccalib=OFF -DBUILD_opencv_contrib_world=OFF -DBUILD_opencv_datasets=OFF -DBUILD_opencv_dpm=OFF -DBUILD_opencv_face=OFF -DBUILD_opencv_fuzzy=OFF -DBUILD_opencv_freetype=OFF -DBUILD_opencv_hdf=OFF -DBUILD_opencv_line_descriptor=ON -DBUILD_opencv_matlab=OFF -DBUILD_opencv_optflow=OFF -DBUILD_opencv_plot=OFF -DBUILD_opencv_reg=OFF -DBUILD_opencv_rgbd=ON -DBUILD_opencv_saliency=ON -DBUILD_opencv_sfm=OFF -DBUILD_opencv_stereo=OFF -DBUILD_opencv_structured_light=OFF -DBUILD_opencv_surface_matching=OFF -DBUILD_opencv_text=OFF -DBUILD_opencv_tracking=OFF -DBUILD_opencv_xfeatures2d=ON -DBUILD_opencv_ximgproc=ON -DBUILD_opencv_xobjdetect=OFF -DBUILD_opencv_nonfree=OFF -DBUILD_opencv_xphoto=OFF ../

OpenREALM is designed in such way, that it takes minimal effort to implement custom SLAM approaches (hopefully). There is basically X important steps to follow:

***

**Make it build, install and searchable**

The easiest way to integrate your custom SLAM is to build and install it system-wide so CMake is able to find it. To do so, you need to provide package support. This is not my business though, so please refer to the CMake docs:
[https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)

***

**Make OpenREALM find and link it**

After making sure you installed your SLAM correctly and CMake is able to find it, you can take the next step. Now we let OpenREALM know what you are up to. This is one of the more complicated steps, so follow it thoroughly.

Right now OpenREALM should only be built with one SLAM framework at a time. This is to prevent errors due to different frameworks using the same shared library but different versions of it (G2O is a typical candidate for this). So our first step is letting CMake know we don't want any of the other potential candidates be built, but our own custom one. 
Go to `modules/realm_vslam/realm_vslam_base/CMakeLists.txt` and do the following:

* Give your custom SLAM a name. This is only used within this CMakeLists file, so it is rather unimportant how exactly you call it. However, make it unique.

```set(VSLAM_IMPL_TYPE "CUSTOM_SLAM")```

* Add library, headers and build flag as well as your future interface class

```
elseif(VSLAM_IMPL_TYPE STREQUAL "CUSTOM_SLAM")
	add_definitions(-DUSE_CUSTOM_SLAM)
	set(VSLAM_IMPL_LIB CustomSLAM)
	set(VSLAM_IMPL_LIB_HEADERS ${CustomSLAM_INCLUDE_DIR})
	set(VSLAM_IF_HEADERS ${root}/include/realm_vslam_base/custom_slam.h)
	set(VSLAM_IF_SOURCES ${root}/src/custom_slam.cpp)
	message(STATUS "Selected Custom SLAM for visual pose estimation")
```
This is one of the crucial steps. So let's understand it line by line:

```
#1: First we check if custom slam was really selected in the beginning (at set(VSLAM_IMPL_TYPE ...)).
#2: We add a definition that is going to be passed into our code so we can instantiate the custom SLAM inside OpenREALM
#3: We set the library name of our custom SLAM. This must be identical to the definition in the CMake config. So basically further down the line we will call find_package(VSLAM_IMPL_LIB), so make sure the name is correct!
#4: At best the headers are found in your cmake target.
#5: This is a first foreshadowing of what's coming. Very soon we will need to implement an interface class, so OpenREALM knows how to pass data to your custom SLAM.
#6: Same as #5 just the source file for your future interface.
#7: Let people know it worked selecting your custom SLAM during configuration phase. It can save trouble, trust me.
```

***

**Provide an interface class on how your SLAM works**

Well done my Padawan. If you did everything right OpenREALM will now be able to find your framework and link against it. However, it is not yet the right time to test it. It would escalate in build errors, because OpenREALM expects to find some interface class that you already named, but won't find any. So here is what to do next.

* Create an interface class

Create the interface class which you named prior in line #5 and #6. So likely something like `custom_slam.h` and `custom_slam.cpp` and put it into the realm_vslam_base folder. Here is a minimal example:

![Visual SLAM interface](https://github.com/laxnpander/OpenREALM/wiki/imgs/vslam_interface_impl.png)

Not that these are just the absolute bare minimum functions to implement. Have a look into visual_slam_IF.h for other virtual functions to implement. Your SLAM should follow this basic workflow, if it doesn't, you are going to have a very hard time to integrate it. But if you ask me, this should be generic enough, isn't it?

You can either directly implement these functions, or let just create empty functions. I'd recommend the latter, so we can first check if your package is correctly found and integrated into OpenREALM before you implement the details on how to use your framework.

***

**Provide a custom settings file**

Ah, you thought you can start already, didn't you? I have to disappoint you. It is not quite ready for a build call. Because OpenREALM is reading all its settings from yaml files, it is convenient to use this for your custom SLAM as well. But you don't have to put too much thought into it right now, we can also leave it empty until we really want to use it.

Go to `modules/realm_vslam/realm_vslam_base/visual_slam_settings.h` and add a settings config for your custom slam. There are several examples in that file already, some of them are not really used anymore but can offer you a nice 'How to'. The minimal working example should look something like this:


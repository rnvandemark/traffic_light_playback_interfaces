cmake_minimum_required(VERSION 3.5)

project(traffic_light_playback_interfaces)

# Default to C++14
if(NOT CMAKE_CXX_STANDARD)
    set(CMAKE_CXX_STANDARD 14)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(builtin_interfaces REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(traffic_light_playback_interfaces
    "action/AnalyzeSoundFile.action"
    "action/DownloadAudio.action"
    "action/PlanTrafficLightStates.action"
    "action/PlaySoundFile.action"
    "msg/AudioCharacteristics.msg"
    "msg/LabeledAudioCharacteristics.msg"
    "msg/OnsetDetectionAlgorithms.msg"
    "msg/PlaybackEvent.msg"
    "msg/PlaybackUpdate.msg"
    "msg/RhythmDetectionAlgorithms.msg"
    "msg/TrafficLightStates.msg"
    "msg/WindowingAlgorithms.msg"
    "srv/PreparePlayback.srv"
    "srv/RequestPlaybackCommand.srv"
    DEPENDENCIES builtin_interfaces
)

ament_package()

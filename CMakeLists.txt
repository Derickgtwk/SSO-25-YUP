cmake_minimum_required (VERSION 3.31)

# SSO-25 (Lowrey Festival organ) built on YUP instead of JUCE. Experimental port.
#
#   cmake -G Ninja -B build -DCMAKE_BUILD_TYPE=Release [-DYUP_DIR=/path/to/yup]
#   cmake --build build --target sso25_vst3_plugin sso25_clap_plugin sso25_standalone_plugin
#
# YUP_DIR: a local YUP checkout. Left empty, CMake clones the commit this port was made with.

set (target_name sso25)
set (target_version "0.9.0")
project (${target_name} VERSION ${target_version})
if (APPLE)
    enable_language (OBJC OBJCXX)   # YUP's Apple sources are Objective-C++
endif()

# Windows: the C++ runtime goes inside the plugin (no Visual C++ Redistributable needed on the user's machine)
set (CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
set (SMTG_USE_STATIC_CRT ON CACHE BOOL "" FORCE)   # the VST3 SDK sets its own runtime flag

set (YUP_DIR "" CACHE PATH "Path to a YUP checkout (leave empty to download)")
set (YUP_GIT_COMMIT 825dbebe31adee7edb45b6364842a30e1fef6ba6)

# Only what the plugin needs: no YUP examples, tests or plugin validators.
set (YUP_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set (YUP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set (YUP_BUILD_PLUGINS OFF CACHE BOOL "" FORCE)
set (YUP_ENABLE_VST3_VALIDATOR OFF CACHE BOOL "" FORCE)
set (YUP_ENABLE_CLAP_VALIDATOR OFF CACHE BOOL "" FORCE)
set (YUP_ENABLE_AUVAL_VALIDATOR OFF CACHE BOOL "" FORCE)
set (YUP_ENABLE_PLUGINVAL OFF CACHE BOOL "" FORCE)

# YUP registers every module and downloads the third-party sources of each one, even of the
# modules this plugin never links (audio file codecs, sqlite). An empty marker stands in for those,
# so that a build machine without access to their download hosts still configures.
foreach (unused flac_library libogg libvorbis opus_library sqlite3_library)
    file (WRITE "${CMAKE_BINARY_DIR}/externals/${unused}/NOT_USED_BY_SSO25" "")
endforeach()

if (YUP_DIR)
    add_subdirectory (${YUP_DIR} yup)
else()
    include (FetchContent)
    FetchContent_Declare (yup
        GIT_REPOSITORY https://github.com/kunitoki/yup.git
        GIT_TAG ${YUP_GIT_COMMIT})
    FetchContent_MakeAvailable (yup)
endif()

# Windows: rive compiles its Direct3D shaders with D3DCompile every time a window creates its
# GPU device, which made each opening of the plugin window slow. Keep the compiled shaders in a
# process-wide cache, and do not abort the host when the compiler only prints warnings.
if (WIN32)
    if (YUP_DIR)
        set (sso25_yup_src "${YUP_DIR}")
    else()
        set (sso25_yup_src "${yup_SOURCE_DIR}")
    endif()
    set (sso25_pm "${sso25_yup_src}/thirdparty/rive/source/renderer/d3d/pipeline_manager.cpp")
    file (READ "${sso25_pm}" sso25_pm_src)
    if (NOT sso25_pm_src MATCHES "SSO25_SHADER_CACHE")
        string (REPLACE "#include <sstream>" "#include <sstream>\n#include <mutex>\n#include <unordered_map> // SSO25_SHADER_CACHE" sso25_pm_src "${sso25_pm_src}")
        string (REPLACE "ComPtr<ID3DBlob> compile_shader_to_blob(" "ComPtr<ID3DBlob> compile_shader_to_blob_uncached(" sso25_pm_src "${sso25_pm_src}")
        string (REPLACE "reinterpret_cast<char*>(errors->GetBufferPointer()));\n    abort();" "reinterpret_cast<char*>(errors->GetBufferPointer()));" sso25_pm_src "${sso25_pm_src}")
        string (REPLACE "}; // namespace rive::gpu::d3d_utils" [=[
ComPtr<ID3DBlob> compile_shader_to_blob(
    DrawType drawType,
    ShaderFeatures shaderFeatures,
    InterlockMode interlockMode,
    ShaderMiscFlags shaderMiscFlags,
    const D3DCapabilities& d3dCapabilities,
    const char* target)
{
  // Never freed: the cache must outlive every device, also while the DLL unloads.
  static std::mutex* lock = new std::mutex();
  static auto* cache = new std::unordered_map<std::string, ComPtr<ID3DBlob>>();
  std::string key = std::string(target) + '\n' +
                    build_shader(drawType, shaderFeatures, interlockMode, shaderMiscFlags,
                                 d3dCapabilities, shader_type_define_from_target(target));
  {
    std::lock_guard<std::mutex> g(*lock);
    auto it = cache->find(key);
    if (it != cache->end())
      return it->second;
  }
  ComPtr<ID3DBlob> blob = compile_shader_to_blob_uncached(drawType, shaderFeatures, interlockMode,
                                                          shaderMiscFlags, d3dCapabilities, target);
  std::lock_guard<std::mutex> g(*lock);
  (*cache)[key] = blob;
  return blob;
}
}; // namespace rive::gpu::d3d_utils]=] sso25_pm_src "${sso25_pm_src}")
        file (WRITE "${sso25_pm}" "${sso25_pm_src}")
    endif()
endif()

# The panel lettering (Liberation, SIL Open Font License: Resources/fonts/OFL.txt)
yup_add_embedded_binary_resources (sso25_assets
    OUT_DIR assets
    HEADER BinaryData.h
    NAMESPACE BinaryData
    RESOURCE_NAMES LiberationSansBold LiberationSansRegular LiberationMonoRegular
    RESOURCES
        ${CMAKE_CURRENT_LIST_DIR}/Resources/fonts/LiberationSans-Bold.ttf
        ${CMAKE_CURRENT_LIST_DIR}/Resources/fonts/LiberationSans-Regular.ttf
        ${CMAKE_CURRENT_LIST_DIR}/Resources/fonts/LiberationMono-Regular.ttf)

yup_audio_plugin (
    TARGET_NAME ${target_name}
    TARGET_VERSION ${target_version}
    TARGET_APP_ID "derickgtwk.SSO-25-YUP"
    TARGET_APP_NAMESPACE "derickgtwk"
    TARGET_CXX_STANDARD 20
    TARGET_IDE_GROUP "SSO-25"
    PLUGIN_ID "derickgtwk.SSO-25-YUP"
    PLUGIN_NAME "SSO-25-YUP"
    PLUGIN_VENDOR "derickgtwk"
    PLUGIN_EMAIL ""
    PLUGIN_VERSION "${target_version}"
    PLUGIN_DESCRIPTION "Lowrey Festival spinet organ (YUP build)"
    PLUGIN_URL "https://github.com/Derickgtwk/sso25"
    PLUGIN_IS_SYNTH ON
    PLUGIN_IS_MONO OFF
    PLUGIN_CLAP_FEATURES instrument synthesizer stereo
    PLUGIN_VST3_CATEGORIES Instrument Synth
    PLUGIN_CREATE_CLAP ON
    PLUGIN_CREATE_VST3 ON
    PLUGIN_CREATE_AU ON
    PLUGIN_CREATE_LV2 ON
    PLUGIN_CREATE_STANDALONE ON
    PLUGIN_AU_MANUFACTURER "Lwry"
    PLUGIN_AU_SUBTYPE "Lfsy"
    PLUGIN_COPY_AFTER_BUILD OFF
    MODULES
        yup::yup_gui
        yup::yup_gui_dialogs
        yup::yup_gui_theme
        yup::yup_audio_processors)

target_sources (${target_name}_shared PRIVATE
    Source/PluginProcessor.cpp
    Source/FactoryPresets.cpp
    Source/PluginEditor.cpp
    Source/Skin.cpp)
target_include_directories (${target_name}_shared PRIVATE Source)
target_include_directories (${target_name}_shared PRIVATE ${CMAKE_BINARY_DIR}/assets)
add_dependencies (${target_name}_shared sso25_assets)

# The font objects go into every plugin binary (an OBJECT library linked straight to each target).
foreach (binary standalone_plugin vst3_plugin clap_plugin lv2_plugin lv2_ttl_generator au_plugin)
    if (TARGET ${target_name}_${binary})
        target_link_libraries (${target_name}_${binary} PRIVATE sso25_assets)
    endif()
endforeach()

# Offline engine test (no framework): renders demo WAVs and checks tuning, locking and foldback.
add_executable (EngineTest tests/EngineTest.cpp)
target_include_directories (EngineTest PRIVATE Source)
target_compile_features (EngineTest PRIVATE cxx_std_17)

# A minimal VST3 host that loads the built plugin and plays it (tests the binary as a DAW would load it).
include (FetchContent)
FetchContent_GetProperties (vst3sdk SOURCE_DIR sso25_vst3sdk_dir)
if (sso25_vst3sdk_dir AND NOT APPLE)   # tested on Windows and Linux
    add_executable (Vst3Host tests/Vst3Host.cpp ${sso25_vst3sdk_dir}/pluginterfaces/base/funknown.cpp)
    target_include_directories (Vst3Host PRIVATE ${sso25_vst3sdk_dir})
    target_compile_features (Vst3Host PRIVATE cxx_std_17)
    if (WIN32)
        target_link_libraries (Vst3Host PRIVATE psapi)
    elseif (UNIX)
        target_link_libraries (Vst3Host PRIVATE ${CMAKE_DL_LIBS})
    endif()
endif()

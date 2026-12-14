cmake_minimum_required(VERSION 3.15)
project(launcher Java)
find_package(Java 1.7 REQUIRED COMPONENTS Development)

include(UseJava)
set(CMAKE_JAVA_JAR_ENTRY_POINT org.PrismLauncher-Multi-Instance-Manager.EntryPoint)
set(CMAKE_JAVA_COMPILE_FLAGS -target 7 -source 7)

set(SRC
    org/PrismLauncher-Multi-Instance-Manager/EntryPoint.java
    org/PrismLauncher-Multi-Instance-Manager/launcher/Launcher.java
    org/PrismLauncher-Multi-Instance-Manager/launcher/impl/AbstractLauncher.java
    org/PrismLauncher-Multi-Instance-Manager/launcher/impl/StandardLauncher.java
    org/PrismLauncher-Multi-Instance-Manager/exception/ParameterNotFoundException.java
    org/PrismLauncher-Multi-Instance-Manager/exception/ParseException.java
    org/PrismLauncher-Multi-Instance-Manager/utils/Parameters.java
    org/PrismLauncher-Multi-Instance-Manager/utils/ReflectionUtils.java
    org/PrismLauncher-Multi-Instance-Manager/utils/logging/Level.java
    org/PrismLauncher-Multi-Instance-Manager/utils/logging/Log.java
    org/PrismLauncher-Multi-Instance-Manager/legacy/LegacyProxy.java
)

set(LEGACY_SRC
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/LegacyFrame.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/LegacyLauncher.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/fix/online/Handler.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/fix/online/OnlineFixes.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/fix/online/OnlineModeFix.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/fix/online/SkinFix.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/Base64.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/api/MojangApi.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/api/Texture.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/json/JsonParseException.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/json/JsonParser.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/url/ByteArrayUrlConnection.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/utils/url/UrlUtils.java
    legacy/net/minecraft/Launcher.java
    legacy/org/PrismLauncher-Multi-Instance-Manager/legacy/LegacyProxy.java
)

add_jar(NewLaunch ${SRC})
add_jar(NewLaunchLegacy ${LEGACY_SRC} INCLUDE_JARS NewLaunch)
install_jar(NewLaunch "${JARS_DEST_DIR}")
install_jar(NewLaunchLegacy "${JARS_DEST_DIR}")

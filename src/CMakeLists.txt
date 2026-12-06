add_executable(Theorem main.cpp)

set(SHADER_SLANG_SOURCES ${PROJECT_SOURCE_DIR}/shaders/shader.slang)
add_slang_shader_target(TheoremShaders SOURCES ${SHADER_SLANG_SOURCES})
add_dependencies(Theorem TheoremShaders)

target_compile_definitions(Theorem PRIVATE
    GLM_ENABLE_EXPERIMENTAL
    _USE_MATH_DEFINES
    VULKAN_HPP_NO_STRUCT_CONSTRUCTORS
    VULKAN_HPP_DISPATCH_LOADER_DYNAMIC
    VULKAN_HPP_HANDLE_ERROR_OUT_OF_DATE_AS_SUCCESS
)

target_link_libraries(Theorem PRIVATE 
    Vulkan::Vulkan 
    glm::glm 
    glfw 
    OpenAL::OpenAL
)

install(TARGETS Theorem DESTINATION bin)

file(GLOB_RECURSE source *.cs Properties/*.cs)
file(GLOB_RECURSE resx *.resx Properties/*.resx)

add_executable(biggerprint ${source} ${resx})
set_property(TARGET biggerprint PROPERTY VS_DOTNET_REFERENCES
      "Microsoft.CSharp"
      "System"
      "System.Xml"
      "System.Xml.Linq"
      "System.Windows.Forms"
      "System.Drawing"
      "System.Data")

set_source_files_properties(${source} PROPERTIES
    VS_CSHARP_SubType "Form"
)

set_source_files_properties(${resx} PROPERTIES
    VS_TOOL_OVERRIDE "Resx"
)

set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_RELWITHDEBINFO "${CMAKE_CURRENT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/bin")

set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_DEBUG "${PROJECT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_MINSIZEREL "${PROJECT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_RELWITHDEB "${PROJECT_SOURCE_DIR}/bin")
set_target_properties(biggerprint PROPERTIES RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/bin")

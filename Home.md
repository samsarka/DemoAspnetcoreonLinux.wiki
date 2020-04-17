This is demo application build on Asp Net core to deploy in service fabric cluster (Ubuntu 16 x62)
**Changes that need to perform in visual Studio 2019**

1) Update the Runtime Identifier to linux-x64
Open all the service .csproj files and update the RuntimeIdentifier as shown below

`<PropertyGroup>`
`<OutputType>Exe</OutputType>`
`<TargetFramework>netcoreapp3.1</TargetFramework>`
`<IsServiceFabricServiceProject>True</IsServiceFabricServiceProject>`
`<RuntimeIdentifier>linux-x64</RuntimeIdentifier>`
`<IsPackable>true</IsPackable>`
`</PropertyGroup>`

2) Update the ServiceManifest.xml to remove .exe extension from Stateless1.exe to Stateless1 ``as shown below

`<CodePackage Name=”Code” Version=”1.0.0″>`
`<EntryPoint>`
`<ExeHost>`
`<Program>Helloworld</Program>`
`</ExeHost>`
`</EntryPoint>`
`</CodePackage>`

3)Select Release and build the application.

4)Select the Service fabric solution from solution explorer and publish to the Azure Service fabric cluster.

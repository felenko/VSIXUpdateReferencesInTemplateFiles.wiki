# VSIXUpdateReferencesInTemplateFiles

Updates all reference versions of the format:<br/>
<#@ assembly Name="$(SolutionDir)\packages\EntireOne.Shared.T4.2.2.25.1\lib\net45\EntireOne.Shared.T4.dll" #>
to actual, used in packages.config

Activation from main Menu:<br/>
![image](https://user-images.githubusercontent.com/2298930/178765621-8869a65b-2d69-483d-981c-4afdd617bf3c.png)
<br/>or Context Menu in Solution explorer

![image](https://user-images.githubusercontent.com/2298930/178767930-2312bdeb-edc5-436b-ba67-1757a7ab9382.png)


Irrespectively on which project in solution command was invoked. It will update all projects in the solution.

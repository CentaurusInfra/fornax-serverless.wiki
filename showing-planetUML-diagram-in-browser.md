some design documents embed planetUML codelet as UML diagram scripts. By default, these scripts show only code block like

<dd>@startuml</dd>
<dd>Alice --> Bob: Authentication Request</dd>
<dd>Bob --> Alice: Authentication Response</dd>
<dd/>
<dd>Alice --&gt; Bob: Another authentication Request</dd>
<dd>Alice &lt;-- Bob: Another authentication Response</dd>
<dd>@enduml</dd>
<p/><p>

In order to make them rendered as UML diagrams, you need to install markdown diagram extension to the browser
* Chrome
https://chrome.google.com/webstore/detail/markdown-diagrams/pmoglnmodacnbbofbgcagndelmgaclel/related?hl=en
* MS Edge
https://microsoftedge.microsoft.com/addons/detail/markdown-diagrams/hceenoomhhdkjjijnmlclkpenkapfihe 

the demo planetUML script block would show as

![image](https://user-images.githubusercontent.com/16367914/169569997-c68741e2-a33e-4102-805a-c21e5287a998.png)



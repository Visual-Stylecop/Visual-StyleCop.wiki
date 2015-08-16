<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <body>
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p /> 
    <h1 class="heading"><span onclick="ExpandCollapse(sectionToggle0)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(sectionToggle0, event)" tabindex="0">Custom C# Language Service</span></h1><div id="sectionSection0" class="section" name="collapseableSection" style="">
        <p>
          StyleCop uses a custom C# language service to create a code model representing the original C# code. Custom StyleCop rules analyzers must
          interact with this custom language service to perform style analysis checks against the C# code.
        </p>
        <p>
          At some point in the future, this custom language service will likely be replaced by an official C# language service coming in a future
          version of Visual Studio. When this change occurs, any existing custom rules analyzers written for StyleCop will need to be updated to reflect
          changes in the code model interface.
        </p>
        <p>
          It is important to note the distinction between the custom C# language service used in StyleCop, and the official C# language service
          that may be included in a future version of Visual Studio. It is not possible to create a dependency on StyleCop's custom C# language service
          for use outside of the StyleCop tool. Companies needing C# language service support should look to the official Visual Studio C# language service
          provider.
        </p>
      </div>
</div>
    </div>
  </body>
</html>
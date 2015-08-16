<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <body>
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p /> 
    <div class="introduction">
      <p>
        StyleCop provides an extensible framework for plugging in custom rules. A custom rules analyzer
        checks the contents of a source code file for adherence to one or more rules which are not already
        covered by the default set of rules shipping with the tool. Custom StyleCop rules will typically
        cover style and consistency guidelines, similar to the default rules.
      </p>
    </div>
    <div class="subSection"><ol><li>       
            <p>
              The first step in creating a custom StyleCop rules analyzer is to create a new class library containing the
              code which executes the rules. To learn how to create a new StyleCop rules analyzer class, see the
              <span sdata="link"><a href="_Authoring a Custom StyleCop Rule.htm">Authoring a Custom StyleCop Rule</a></span> topic.
            </p>
            <p>
              The project containing your custom rules analyzer must also contain an Xml file which describes the 
              rules exposed by your analyzer. See the <span sdata="link"><a href="Authoring-Rules-Metadata">Authoring Rules Metadata</a></span>
              topic for help creating a metadata file for your analyzer.
            </p>
            <p>
              If your custom rules should expose settings that can be configured by the user, it may be desirable to define properties
              which will be displayed on the standard StyleCop settings dialog. To learn how to author and display custom
              StyleCop rules properties, see the <span sdata="link"><a href="Adding-Custom-Rule-Settings">Adding Custom Rule Settings</a></span> topic.
            </p>
            <p>
              The final step in creating a custom StyleCop rules analyzer is building and installing the assembly containing
              the code and metadata. The <span sdata="link"><a href="Installing-a-Custom-Rule">Installing a Custom Rule</a></span>
              topic describes how to install a custom rules analyzer.
            </p>
        </li></ol></div>
</div>
    </div>
  </body>
</html>
<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <body>
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p /> 
    <div class="introduction">
      <p>
        Custom StyleCop rules can be installed by simply copying the assembly containing the rules to the directory 
        that contains StyleCop.dll, or any subdirectory under that directory. StyleCop will load the 
        new assembly and discover the rules within the assembly automatically, provided that each rule inherits from 
        the <span sdata="cer" target="T:StyleCop.SourceAnalyzer"><a href="T_StyleCop_SourceAnalyzer.htm">SourceAnalyzer</a></span> class, contains an instance 
        of the <span sdata="cer" target="T:StyleCop.SourceAnalyzerAttribute"><a href="T_StyleCop_SourceAnalyzerAttribute.htm">SourceAnalyzerAttribute</a></span> attribute, and 
        also contains a well-formatted Xml metadata document with the same name as the rule class.
      </p>
      <p>
        To learn how to author a custom StyleCop rules analyzer, see the <span sdata="link"><a href="_Writing Custom Rules for StyleCop.htm">Writing Custom Rules for StyleCop</a></span>
        topic.
      </p>
    </div>
</div>
    </div>
  </body>
</html>
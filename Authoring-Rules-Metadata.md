<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <body>
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p /> 
    <div class="introduction">
      <p>
        A custom StyleCop rules analyzer must be accompanied by an Xml metadata file describing the list of rules
        enforced by the analyzer, as well as any user settings exposed by the analyzer. This topic describes the 
        format of a custom rules analyzer Xml metadata file.
      </p>
      <p>
        To learn how to author a custom StyleCop rules analyzer, see the <span sdata="link"><a href="_Writing Custom Rules for StyleCop.htm">Writing Custom Rules for StyleCop</a></span> 
        topic.
      </p>
    </div>
    <h1 class="heading"><span onclick="ExpandCollapse(sectionToggle0)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(sectionToggle0, event)" tabindex="0">Authoring rules metadata</span></h1><div id="sectionSection0" class="section" name="collapseableSection" style="">
        <p>
          Every StyleCop rules analyzer class must have an associated rules metadata file, which is an Xml document 
          located within the same project as the rules analyzer class, with the same name. To create a rules metadata 
          file, open the Visual Studio project containing your custom StyleCop rules analyzer (or create a new one).
          Right-click on the project node, select Add-&gt;New Item, and select Xml File from the list of available item 
          types. Ensure that the Xml file has the same name as custom rules class. For example, if the custom rules class 
          is named CustomRules, and is located within a file called CustomRules.cs, the rules metadata Xml file should be 
          named CustomRules.xml, and should be placed within the same directory as the CustomRules.cs file. Once the Xml 
          document is created, right-click on the file in Solution Explorer and select Properties. Change the Build Action 
          property for the file to Embedded Resource.
        </p>
        <p>
          The contents of the rules metadata file provide a friendly name and description for the rules class, as well as 
          the list of rules enforced and any optional properties which can be set for the rule. For example:
        </p>
        <p>
          <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
&lt;SourceAnalyzer Name="My Custom Rules"&gt;
  &lt;Description&gt;
    Custom rules enforcing blah blah blah.
  &lt;/Description&gt;
  &lt;Rules&gt;
    &lt;RuleGroup Name="Fun Rules You Will Love"&gt;
      &lt;Rule Name="BlockStatementsShouldNotBeEmpty" CheckId="MY1000"&gt;
        &lt;Context&gt;A block statement should always contain child statements.&lt;/Context&gt;
        &lt;Description&gt;Validates that the code does not contain any empty block statements.&lt;/Description&gt;
      &lt;/Rule&gt;
      &lt;Rule Name="CodeMustNotContainHardcodedStrings" CheckId="MY1001"&gt;
        &lt;Context&gt;The code should not contain any hard-coded strings.&lt;/Context&gt;
        &lt;Description&gt;Validates that the code does not contain any hard-coded strings.&lt;/Description&gt;
      &lt;/Rule&gt;
    &lt;/RuleGroup&gt;
  &lt;/Rules&gt;
&lt;/SourceAnalyzer&gt;
          </pre></td></tr></table></span></div>
        </p>
        <p>
          The RuleGroup node may be ommitted completely if the list of rules is short and does not need to be 
          sub-categorized into groups. Each rule must have a unique rule name, and a unique CheckId. The CheckId 
          value must consist of six characters, beginning with a unique two-letter code idenfying your organization, 
          followed by a unique four-digit number. The context string for a rule will appear in the Visual Studio error 
          list when a violation of the rule is discovered. The rule description appears within the StyleCop settings 
          dialog, to provide more detail about the rule.
        </p>
        <p>
          To expose custom settings which the end-user can configure to control the behavior of your custom rules,
          see the <span sdata="link"><a href="_Adding Custom Rule Settings.htm">Adding Custom Rule Settings</a></span> page.
        </p>
      </div>
</div>
    </div>
  </body>
</html>
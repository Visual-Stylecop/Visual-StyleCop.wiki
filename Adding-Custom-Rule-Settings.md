<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <head>
    <META HTTP-EQUIV="Content-Type" CONTENT="text/html; charset=UTF-8" />
    <META NAME="save" CONTENT="history" />
  </head>
  <body>
    <div id="header">
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p /> 
    <div class="introduction">
      <p>
        Custom StyleCop rules analyzers can define optional settings which the end-user can configure to control
        the behavior of rules.
      </p>
      <p>
        This article describes how to add settable properties to your custom rules analyzer. To learn how to create a 
        custom StyleCop rules analyzer, see the <span sdata="link"><a href="_Writing Custom Rules for StyleCop.htm">Writing Custom Rules for StyleCop</a></span>
        article.
      </p>
    </div>
    <h1 class="heading"><span onclick="ExpandCollapse(sectionToggle0)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(sectionToggle0, event)" tabindex="0">Creating Custom Properties</span></h1><div id="sectionSection0" class="section" name="collapseableSection" style="">
        <p>
          A custom rules property must be defined within the analyzer's Xml metadata file. Each property will be given a unique name, which can be used
          to get or set the value of the property within the rule analyzer code. The property can be exposed on the StyleCop settings dialog, allowing
          the end-user to set the value of the property. The value set by the user will be stored within a StyleCop settings file, and loaded by StyleCop
          when the tool is run.
        </p>
        <p>
          To add a custom property for a rules analyzer, open the rule analyzer's <span sdata="link"><a href="_Authoring Rules Metadata.htm">Authoring Rules Metadata</a></span>, 
          and add a Properties section, as shown below:
        </p>
        <p>
          <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
&lt;SourceAnalyzer Name="MyCustomRules"&gt;
  &lt;Description&gt;
    ...
  &lt;/Description&gt;
  &lt;Properties&gt;
    &lt;!-- Defines the settable properties for this rules analyzer --&gt;
  &lt;/Properties&gt;
  &lt;Rules&gt;
    ...
  &lt;/Rules&gt;
&lt;/SourceAnalyzer&gt;
              </pre></td></tr></table></span></div>
        </p>
        <p>
          There are four types of properties which can be defined for a rules analyzer: BooleanProperty, IntegerProperty, StringProperty, and CollectionProperty. 
          A property is defined using the following syntax:
        </p>
        <p>
          <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
&lt;PropertyType
  Name=value
  DefaultValue=value
  FriendlyName=value
  Description=value
  DisplaySettings=value
  Merge=value
  Aggregate=value
/&gt;
          </pre></td></tr></table></span></div>
          </p>
        <p>
          The Name attribute defines the name of the property. This name will be used to access the property within the rules analyzer code.
          The DefaultValue attribute is optional, and defines the default value for the property. This value will be used if the property
          has not been set by the user. The FriendlyName attribute defines a short friendly name to display to the user. The Description
          attribute defines a longer description of the property. The DisplaySettings attribute indicates whether to display the property
          on the default StyleCop settings page. The DisplaySettings property is currently only valid for boolean properties, and will be
          ignored for other property types. The Merge property is also optional, and determines whether to merge the value of the property
          together if multiple StyleCop settings files are loaded for a project. If the value is set to false, the most local value of 
          the property will be used, and all other values set for this property will be ignored. The Aggregate attribute is only valid
          for the CollectionProperty type. If this attribute is set to true and the property is set within multiple settings files which are
          loaded for a project, all of the values within each of the collections will be aggregated together. If the value is set to false,
          only the values from the most local settings file will be used, and all other values will be ignored.
        </p>
        <p>
          For example, the following code defines each of the four types of properties.
        </p>
        <p>
          <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
&lt;Properties&gt;
  &lt;BooleanProperty
    Name="CheckPrivateMembers"
    DefaultValue="true"
    FriendlyName="Check Privates"
    Description="Indicates whether to enforce the rules on private members."
  /&gt;
  &lt;StringProperty
    Name="CompanyName"
    DefaultValue=""
    FriendlyName="Company Name"
    Description="The required company name which must appear in the file header."
    /&gt;
  &lt;IntegerProperty
    Name="ClassCount"
    DefaultValue="1"
    FriendlyName="Class Count"
    Description="The maximum number of classes which may appear in a single file."
    /&gt;
  &lt;CollectionProperty
    Name="Prefixes"
    Aggregate="True"
    FriendlyName="Valid prefixes"
    Description="The list of allowed prefixes for variable and field names."&gt;
  &lt;/CollectionProperty&gt;
&lt;/Properties&gt;
          </pre></td></tr></table></span></div>
        </p>
        <p>
          Once a property has been defined in the analyzer's Xml metadata file, the property must be exposed on the StyleCop settings dialog to
          allow the end-user to set the value of the property. For boolean properties, StyleCop will automatically display the property on the 
          Rules page of the settings dialog when the analyzer node is selected, unless the DisplaySettings attribute on the property is set to false.
        </p>
        <p>
          For non-boolean properties, or boolean properties with the DisplaySettings attribute set to false, custom UI must be written to expose
          the property to the end-user. To learn how to expose properties on a custom settings page, see the <span sdata="link"><a href="_Adding a Custom StyleCop Settings Page.htm">Adding a Custom StyleCop Settings Page</a></span> page.
        </p>
        <p>
          Once a property has been defined within an analyzer's metadata Xml file, the property value can be read within the rule analyzer code through the 
          <span sdata="cer" target="M:StyleCop.StyleCopAddIn.GetSetting(StyleCop.Settings,System.String)"><a href="M_StyleCop_StyleCopAddIn_GetSetting.htm">GetSetting(Settings, String)</a></span> method. For example,
          to read the currently set value for the boolean CheckPrivateMembers property defined above, the rule analyzer could execute the following code:
        </p>
        <p>
          <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
public override void AnalyzeDocument(CodeDocument document)
{
    BooleanProperty checkPrivatesProperty = this.GetSetting(document.Settings, "CheckPrivateMembers") as BooleanProperty;
    if (value != null)
    {
        Console.WriteLine("The property value is set to: " + checkPrivatesProperty.Value);
    }
}</pre></td></tr></table></span></div>
        </p>
      </div>
     </div>
    </div>
  </body>
</html>
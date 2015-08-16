<html xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:MSHelp="http://msdn.microsoft.com/mshelp" xmlns:mshelp="http://msdn.microsoft.com/mshelp" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <body>
    <div id="mainSection">
      <div id="mainBody">
        <div id="allHistory" class="saveHistory" onsave="saveAll()" onload="loadAll()" />
        <font color="DarkGray"></font>
        <p />  
    <div class="introduction">
      <p>
        This article explains how to create a custom wrapper which loads and runs the StyleCop toolset, allowing StyleCop
        to be integrated into a custom build environment. To learn how to integrate StyleCop into an MSBuild-based
        build environment, see the <span sdata="link">
          <a href="_Integrating%20StyleCop%20into%20MSBuild.htm">Integrating StyleCop into MSBuild</a></span>
        topic.
      </p>
    </div>
    <h3 class="procedureSubHeading">Creating a Custom StyleCop Wrapper</h3><div class="subSection"><ol><li>      
            <p>
              The first step in creating custom wrapper code for StyleCop is to create an instance of the
              <span sdata="cer" target="T:StyleCop.StyleCopConsole"><a href="T_StyleCop_StyleCopConsole.htm">StyleCopConsole</a></span> class. The StyleCopConsole
              instance provides functionality for running StyleCop in a command-line based application, suitable
              for a custom build environment.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
StyleCopConsole console = new StyleCopConsole(null, true, null, null, true);
              </pre></td></tr></table></span></div>
            </p>
            <p>
              The code example above will create an instance of the <span sdata="cer" target="T:StyleCop.StyleCopConsole"><a href="T_StyleCop_StyleCopConsole.htm">StyleCopConsole</a></span>
              class with the default settings. It is possible to control the input and output of StyleCop by passing values into
              the StyleCopConsole constructor. For example, it is possible to provide the path to a StyleCop settings file containing
              the settings to be used during the analysis, rather than the default settings files. It is also possible to provide
              an alternate path for the output file containing the analysis results. Finally, it is possible to provide a
              collection of paths where StyleCop should search for assemblies containing StyleCop rules analyzers. Furthermore,
              it is possible to instruct StyleCop to skip loading rules analyzers from the default location.
            </p>
            <p>
              The next step in creating a custom StyleCop wrapper is to create an instance of the <span sdata="cer" target="T:StyleCop.Configuration"><a href="T_StyleCop_Configuration.htm">Configuration</a></span>
              class. This object will specify the collection of preprocessor flags that should be set while performing the 
              style analysis. For example, it is common for code to include <span class="code">#if DEBUG</span> statements.
              By creating a Configuration class which defines the DEBUG flag, StyleCop will include code within <span class="code">#if DEBUG</span>
              regions during the analysis.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
Configuration configuration = new Configuration(new string[] { "DEBUG" });
              </pre></td></tr></table></span></div>
            </p>
            <p>
              Next, create one or more <span sdata="cer" target="T:StyleCop.CodeProject"><a href="T_StyleCop_CodeProject.htm">CodeProject</a></span> objects
              and add the collection of source code files to analyze within each project. A CodeProject class represents
              a collection of code files located beneath a common root path.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
List&lt;CodeProject&gt; projects = new List&lt;CodeProject&gt;();                
foreach (string myProject in this.myProjects)
{
    CodeProject project = new CodeProject(myProject.Path.GetHashCode(), myProject.Path, configuration);

    // Add each source file to this project.
    foreach (string sourceFilePath in myProject.FilesToAnalyze)
    {
        console.Core.Environment.AddSourceCode(project, sourceFilePath, null);
    }
    
    projects.Add(project);
}</pre></td></tr></table></span></div>
            </p>
            <p>
              After submitting each of the source code files to analyze, the next step is to register for StyleCop
              output events. These events will be called whenever output is generated from StyleCop during the style analysis.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
console.OutputGenerated += this.OnOutputGenerated;
console.ViolationEncountered += this.OnViolationEncountered;
              </pre></td></tr></table></span></div>
            </p>
            <p>
              The <span sdata="cer" target="E:StyleCop.StyleCopConsole.OutputGenerated"><a href="E_StyleCop_StyleCopConsole_OutputGenerated.htm">OutputGenerated</a></span> event
              is called whenever textual output is generated during an analysis. This output should typically be written
              into a log file. The <span sdata="cer" target="E:StyleCop.StyleCopConsole.ViolationEncountered"><a href="E_StyleCop_StyleCopConsole_ViolationEncountered.htm">ViolationEncountered</a></span>
              event is fired whenever a rules violation is discovered in one of the source code files being analyzed.
              Register to this event to publish StyleCop rules violations to your build system.
            </p>
            <p>
              The final step in creating the StyleCop wrapper is to start the analysis. This is done by executing the 
              <span sdata="cer" target="M:StyleCop.StyleCopConsole.Start(System.Collections.Generic.IList{StyleCop.CodeProject},System.Boolean)"><a href="M_StyleCop_StyleCopConsole_Start.htm">Start(IList<span class="languageSpecificText"><span class="cs">&lt;</span><span class="vb">(Of </span><span class="cpp">&lt;</span><span class="nu">(</span></span>CodeProject<span class="languageSpecificText"><span class="cs">&gt;</span><span class="vb">)</span><span class="cpp">&gt;</span><span class="nu">)</span></span>, Boolean)</a></span>
              method.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
console.Start(projects, false);
              </pre></td></tr></table></span></div>
            </p>
            <p>
              Finally, clean up after running the tool by unregistering for events and disposing the console object.
            </p>
            <p>
              <div class="code"><span codeLanguage="other"><table width="100%" cellspacing="0" cellpadding="0"><tr><th><span class="copyCode" onclick="CopyCode(this)" onkeypress="CopyCode_CheckKey(this, event)" onmouseover="ChangeCopyCodeIcon(this)" onmouseout="ChangeCopyCodeIcon(this)" tabindex="0">Code</span></th></tr><tr><td colspan="2"><pre>
console.OutputGenerated -= this.OnOutputGenerated;
console.ViolationEncountered -= this.OnViolationEncountered;
console.Dispose();
              </pre></td></tr></table></span></div>
            </p>
        </li></ol></div>
</div>
    </div>
  </body>
</html>
<article class="markdown-body entry-content" itemprop="text"><h2><a id="user-content-table-of-contents" class="anchor" aria-hidden="true" href="#table-of-contents"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Table of Contents</h2>
<ul>
<li><a href="#preface">Preface</a></li>
<li><a href="#1-programming-specification">1. Programming Specification</a>
<ul>
<li><a href="#naming-conventions">Naming Conventions</a></li>
<li><a href="#constant-conventions">Constant Conventions</a></li>
<li><a href="#formatting-style">Formatting Style</a></li>
<li><a href="#oop-rules">OOP Rules</a></li>
<li><a href="#collection">Collection</a></li>
<li><a href="#concurrency">Concurrency</a></li>
<li><a href="#flow-control-statements">Flow Control Statements</a></li>
<li><a href="#code-comments">Code Comments</a></li>
<li><a href="#other">Other</a></li>
</ul>
</li>
<li><a href="#2-exception-and-logs">2. Exception and Logs</a>
<ul>
<li><a href="#exception">Exception</a></li>
<li><a href="#logs">Logs</a></li>
</ul>
</li>
<li><a href="#3-mysql-rules">3. MySQL Rules</a>
<ul>
<li><a href="#table-schema-rules">Table Schema Rules</a></li>
<li><a href="#index-rules">Index Rules</a></li>
<li><a href="#sql-rules">SQL Rules</a></li>
<li><a href="#orm-rules">ORM Rules</a></li>
</ul>
</li>
<li><a href="#4-project-specification">4. Project Specification</a>
<ul>
<li><a href="#application-layers">Application Layers</a></li>
<li><a href="#library-specification">Library Specification</a></li>
<li><a href="#server-specification">Server Specification</a></li>
</ul>
</li>
<li><a href="#5-security-specification">5. Security Specification</a></li>
</ul>
<h2><a id="user-content-preface" class="anchor" aria-hidden="true" href="#preface"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Preface</h2>
<p>We are pleased to present <strong>Alibaba Java Coding Guidelines</strong>, which consolidates the best programming practices from Alibaba Group's technical teams. A vast number of Java programming teams impose demanding requirements on code quality across projects as we encourage reuse and better understanding of each other's programs. We have seen many programming problems in the past. For example, defective database table structures and index designs may cause software architecture flaws and performance risks. As another example, confusing code structures make it difficult to maintain. Furthermore, vulnerable code without authentication is prone to hackers’ attacks. To address those kinds of problems, we developed this document for Java developers in Alibaba.</p>
<p>This document consists of five parts: <em><strong>Programming Specification</strong></em>, <em><strong>Exception and Logs</strong></em>, <em><strong>MySQL Specification</strong></em>, <em><strong>Project Specification</strong></em> and <em><strong>Security Specification</strong></em>. Based on the severity of the concerns, each specification is classified into three levels: <em><strong>Mandatory</strong></em>, <em><strong>Recommended</strong></em> and <em><strong>Reference</strong></em>. Further clarification is expressed in:<br>
(1) "<strong>Description</strong>", which explains the content;<br>
(2) "<strong>Positive examples</strong>", which describe recommended coding and implementation approaches;<br>
(3) "<strong>Counter examples</strong>", which describe precautions and actual error cases.</p>
<p>The main purpose of this document is to help developers improve code quality. As a result, developers can minimize potential and repetitive code errors. In addition, specification is essential to modern software architectures, which enable effective  collaborations. As an analogy, traffic regulations are intended to protect public safety rather than to deprive the rights of driving. It is easy to imagine the chaos of traffic without speed limits and traffic lights. Instead of destroying the creativity and elegance of program, the purpose of developing appropriate specification and standards of software is to improve the efficiency of collaboration by limiting excessive personalization.</p>
<p>We will continue to collect feedback from the community to improve Alibaba Java Coding Guidelines.</p>
<h2><a id="user-content-1-programming-specification" class="anchor" aria-hidden="true" href="#1-programming-specification"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Programming Specification</h2>
<h3><a id="user-content-naming-conventions" class="anchor" aria-hidden="true" href="#naming-conventions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Naming Conventions</h3>
<p>1. <strong>[Mandatory]</strong> Names should not start or end with an underline or  a dollar sign.</p>
<blockquote>
<p>Counter example:  _name / __name / $Object / name_ / name$ / Object$</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Using Chinese, Pinyin, or Pinyin-English mixed spelling in naming is strictly prohibited. Accurate English spelling and grammar will make the code readable, understandable, and maintainable.</p>
<blockquote>
<p>Positive example:  alibaba / taobao / youku / Hangzhou. In these cases, Chinese proper names in Pinyin are acceptable.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Class names should be nouns in UpperCamelCase except domain models: DO, BO, DTO, VO, etc.</p>
<blockquote>
<p>Positive example: MarcoPolo  /  UserDO  /  HtmlDTO  /  XmlService  /  TcpUdpDeal / TaPromotion<br>
Counter example: marcoPolo  /  UserDo  /  HTMLDto  /  XMLService  /  TCPUDPDeal / TAPromotion</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> Method names, parameter names, member variable names, and local variable names should be written in lowerCamelCase.</p>
<blockquote>
<p>Positive example:  localValue / getHttpMessage()  /  inputUserId</p>
</blockquote>
<p>5. <strong>[Mandatory]</strong> Constant variable names should be written in upper characters separated by underscores. These names should be semantically complete and clear.</p>
<blockquote>
<p>Positive example:  MAX_STOCK_COUNT<br>
Counter example:  MAX_COUNT</p>
</blockquote>
<p>6. <strong>[Mandatory]</strong> Abstract class names must start with <em>Abstract</em> or <em>Base</em>. Exception class names must end with <em>Exception</em>. Test case names shall start with the class names to be tested and end with <em>Test</em>.</p>
<p>7. <strong>[Mandatory]</strong> Brackets are a part of an Array type. The definition could be: <em>String[] args;</em></p>
<blockquote>
<p>Counter example: <em>String args[];</em></p>
</blockquote>
<p>8. <strong>[Mandatory]</strong> Do not add 'is' as prefix while defining Boolean variable, since it may cause a serialization exception in some Java frameworks.</p>
<blockquote>
<p>Counter example: <em>boolean isSuccess;</em> The method name will be <code>isSuccess()</code> and then RPC framework will deduce the variable name as 'success', resulting in a serialization error since it cannot find the correct attribute.</p>
</blockquote>
<p>9. <strong>[Mandatory]</strong> A package should be named in lowercase characters. There should be only one English word after each dot. Package names are always in singular format while class names can be in plural format if necessary.</p>
<blockquote>
<p>Positive example:  <code>com.alibaba.open.util</code> can be used as a package name for utils;
<code>MessageUtils</code> can be used as a class name.</p>
</blockquote>
<p>10. <strong>[Mandatory]</strong> Uncommon abbreviations should be avoided for the sake of legibility.</p>
<blockquote>
<p>Counter example: AbsClass (AbstractClass); condi (Condition)</p>
</blockquote>
<p>11. <strong>[Recommended]</strong>  The pattern name is recommended to be included in the class name if any design pattern is used.</p>
<blockquote>
<p>Positive example: <code>public class OrderFactory;</code>
<code>public class LoginProxy;</code>  <code>public class ResourceObserver;</code><br>
Note:  Including corresponding pattern names helps readers understand ideas in design patterns quickly.</p>
</blockquote>
<p>12. <strong>[Recommended]</strong> Do not add any modifier, including <code>public</code>, to methods in interface classes for coding simplicity. Please add valid <em>Javadoc</em> comments for methods. Do not define any variables in the interface except for the common constants of the application.</p>
<blockquote>
<p>Positive example: method definition in the interface: <code>void f();</code><br>
constant definition: <code>String COMPANY = "alibaba";</code><br>
Note: In JDK8 it is allowed to define a default implementation for interface methods, which is valuable for all implemented classes.</p>
</blockquote>
<p>13. There are two main rules for interface and corresponding implementation class naming:<br>
  1) <strong>[Mandatory]</strong> All <em>Service</em> and <em>DAO</em> classes must be interfaces based on SOA principle. Implementation class names should end with <em>Impl</em>.</p>
<blockquote>
<p>Positive example: <code>CacheServiceImpl</code> to implement <code>CacheService</code>.</p>
</blockquote>
<p>  2) <strong>[Recommended]</strong> If the interface name is to indicate the ability of the interface, then its name should be an adjective.</p>
<blockquote>
<p>Positive example: <code>AbstractTranslator</code> to implement <code>Translatable</code>.</p>
</blockquote>
<p>14. <strong>[For Reference]</strong> An Enumeration class name should end with <em>Enum</em>. Its members should be spelled out in upper case words, separated by underlines.</p>
<blockquote>
<p>Note: Enumeration is indeed a special constant class and all constructor methods are private by default.<br>
Positive example: Enumeration name: <code>DealStatusEnum</code>; Member name: <code>SUCCESS / UNKOWN_REASON</code>.</p>
</blockquote>
<p>15. <strong>[For Reference]</strong> Naming conventions for different package layers:<br>
  A) Naming conventions for Service/DAO layer methods<br>
    1) Use <code>get</code> as name prefix for a method to get a single object.<br>
    2) Use <code>list</code> as name prefix for a method to get multiple objects.<br>
    3) Use <code>count</code> as name prefix for a statistical method.<br>
    4) Use <code>insert</code> or <code>save</code> (recommended) as name prefix for a method to save data.<br>
    5) Use <code>delete</code> or <code>remove</code> (recommended) as name prefix for a method to remove data.<br>
    6) Use <code>update</code> as name prefix for a method to update data.<br>
  B) Naming conventions for Domain models<br>
    1) Data Object: *DO, where * is the table name.<br>
    2) Data Transfer Object: *DTO, where * is a domain-related name.<br>
    3) Value Object: *VO, where * is a website name in most cases.<br>
    4) POJO generally point to DO/DTO/BO/VO but cannot be used in naming as *POJO.</p>
<h3><a id="user-content-constant-conventions" class="anchor" aria-hidden="true" href="#constant-conventions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Constant Conventions</h3>
<p>1. <strong>[Mandatory]</strong> Magic values, except for predefined, are forbidden in coding.</p>
<blockquote>
<p>Counter example:  String key = "Id#taobao_" + tradeId;</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> 'L' instead of 'l' should be used for long or Long variable because 'l' is easily to be regarded as number 1 in mistake.</p>
<blockquote>
<p>Counter example: <code>Long a = 2l</code>, it is hard to tell whether it is number 21 or Long 2.</p>
</blockquote>
<p>3. <strong>[Recommended]</strong> Constants should be placed in different constant classes based on their functions. For example, cache related constants could be put in <code>CacheConsts</code> while configuration related constants could be kept in <code>ConfigConsts</code>.</p>
<blockquote>
<p>Note: It is difficult to find one constant in one big complete constant class.</p>
</blockquote>
<p>4. <strong>[Recommended]</strong> Constants can be shared in the following 5 different layers: <em>shared in multiple applications; shared inside an application;  shared in a sub-project;  shared in a package; shared in a class</em>.<br>
  1) Shared in multiple applications: keep in  a library, under <code>constant</code> directory in client.jar;<br>
  2) Shared in an application: keep in shared modules within the application, under <code>constant</code> directory;<br>
  Counter example: Obvious variable names should also be defined as common shared constants in an application. The following definitions caused an exception in the production environment: it returns <em>false</em>, but is expected to return <em>true</em> for <code>A.YES.equals(B.YES)</code>.<br>
  Definition in Class A: <code>public static final String YES = "yes";</code><br>
  Definition in Class B: <code>public static final String YES = "y";</code><br>
  3) Shared in a sub-project: placed under <code>constant</code> directory in the current project;<br>
  4) Shared in a package: placed under <code>constant</code> directory in current package;<br>
  5) Shared in a class: defined as 'private static final' inside class.</p>
<p>5. <strong>[Recommended]</strong> Use an enumeration class if values lie in a fixed range or if the variable has attributes. The following example shows that extra information (which day it is) can be included in enumeration:</p>
<blockquote>
<p>Positive example: public Enum{ MONDAY(1), TUESDAY(2), WEDNESDAY(3), THURSDAY(4), FRIDAY(5), SATURDAY(6), SUNDAY(7);}</p>
</blockquote>
<h3><a id="user-content-formatting-style" class="anchor" aria-hidden="true" href="#formatting-style"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Formatting Style</h3>
<p>1. <strong>[Mandatory]</strong> Rules for braces. If there is no content, simply use <em>{}</em> in the same line. Otherwise:<br>
  1) No line break before the opening brace.<br>
  2) Line break after the opening brace.<br>
  3) Line break before the closing brace.<br>
  4) Line break after the closing brace, <em>only if</em> the brace terminates a statement or terminates a method body, constructor or named class. There is <em>no</em>    line break after the closing brace if it is followed by <code>else</code> or a comma.</p>
<p>2. <strong>[Mandatory]</strong> No space is used between the '(' character and its following character. Same for the ')' character and its preceding character. Refer to the <em>Positive Example</em> at the 5th rule.</p>
<p>3. <strong>[Mandatory]</strong> There must be one space between keywords, such as if/for/while/switch, and parentheses.</p>
<p>4. <strong>[Mandatory]</strong> There must be one space at both left and right side of operators, such as '=', '&amp;&amp;', '+', '-', <em>ternary operator</em>, etc.</p>
<p>5. <strong>[Mandatory]</strong> Each time a new block or block-like construct is opened, the indent increases by four spaces. When the block ends, the indent returns to the previous indent level. Tab characters are not used for indentation.</p>
<blockquote>
<p>Note: To prevent tab characters from being used for indentation, you must configure your IDE. For example, "Use tab character" should be unchecked in IDEA, "insert spaces for tabs" should be checked in Eclipse.<br>
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> main(<span class="pl-k">String</span>[] args) {
    <span class="pl-c"><span class="pl-c">//</span> four spaces indent</span>
    <span class="pl-smi">String</span> say <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>hello<span class="pl-pds">"</span></span>;
    <span class="pl-c"><span class="pl-c">//</span> one space before and after the operator</span>
    <span class="pl-k">int</span> flag <span class="pl-k">=</span> <span class="pl-c1">0</span>;
    <span class="pl-c"><span class="pl-c">//</span> one space between 'if' and '('; </span>
    <span class="pl-c"><span class="pl-c">//</span> no space between '(' and 'flag' or between '0' and ')'</span>
    <span class="pl-k">if</span> (flag <span class="pl-k">==</span> <span class="pl-c1">0</span>) {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(say);
    }
    <span class="pl-c"><span class="pl-c">//</span> one space before '{' and line break after '{'</span>
    <span class="pl-k">if</span> (flag <span class="pl-k">==</span> <span class="pl-c1">1</span>) {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>world<span class="pl-pds">"</span></span>);
    <span class="pl-c"><span class="pl-c">//</span> line break before '}' but not after '}' if it is followed by 'else'</span>
    } <span class="pl-k">else</span> {  
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>ok<span class="pl-pds">"</span></span>);
    <span class="pl-c"><span class="pl-c">//</span> line break after '}' if it is the end of the block</span>
    }
}</pre></div>
<p>6. <strong>[Mandatory]</strong> Java code has a column limit of 120 characters. Except import statements, any line that would exceed this limit must be line-wrapped as follows:<br>
  1) The second line should be intented at 4 spaces with respect to the first one. The third line and following ones should align with the second line.<br>
  2) Operators should be moved to the next line together with following context.<br>
  3) Character '.' should be moved to the next line together with the method after it.<br>
  4) If there are multiple parameters that extend over the maximum length, a line break should be inserted after a comma.<br>
  5) No line breaks should appear before parentheses.</p>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">StringBuffer</span> sb <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">StringBuffer</span>();
<span class="pl-c"><span class="pl-c">//</span> line break if there are more than 120 characters, and 4 spaces indent at</span>
<span class="pl-c"><span class="pl-c">//</span> the second line. Make sure character '.' moved to the next line </span>
<span class="pl-c"><span class="pl-c">//</span> together.  The third and fourth lines are aligned with the second one. </span>
sb<span class="pl-k">.</span>append(<span class="pl-s"><span class="pl-pds">"</span>zi<span class="pl-pds">"</span></span>)<span class="pl-k">.</span>append(<span class="pl-s"><span class="pl-pds">"</span>xin<span class="pl-pds">"</span></span>)<span class="pl-c1">.</span>
    .append(<span class="pl-s"><span class="pl-pds">"</span>huang<span class="pl-pds">"</span></span>)<span class="pl-c1">...</span>
    .append(<span class="pl-s"><span class="pl-pds">"</span>huang<span class="pl-pds">"</span></span>)<span class="pl-c1">...</span>
    .append(<span class="pl-s"><span class="pl-pds">"</span>huang<span class="pl-pds">"</span></span>);</pre></div>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">StringBuffer</span> sb <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">StringBuffer</span>();
<span class="pl-c"><span class="pl-c">//</span> no line break before '('</span>
sb<span class="pl-k">.</span>append(<span class="pl-s"><span class="pl-pds">"</span>zi<span class="pl-pds">"</span></span>)<span class="pl-k">.</span>append(<span class="pl-s"><span class="pl-pds">"</span>xin<span class="pl-pds">"</span></span>)<span class="pl-c1">..</span><span class="pl-k">.</span>append
    (<span class="pl-s"><span class="pl-pds">"</span>huang<span class="pl-pds">"</span></span>);  
<span class="pl-c"><span class="pl-c">//</span> no line break before ',' if there are multiple params</span>
invoke(args1, args2, args3, <span class="pl-c1">...</span>
    , argsX);</pre></div>
<p>7. <strong>[Mandatory]</strong> There must be one space between a comma and the next parameter for methods with multiple parameters.</p>
<blockquote>
<p>Positive example: One space is used after the <em>','</em> character in the following method definition.</p>
</blockquote>
<div class="highlight highlight-source-java"><pre>f(<span class="pl-s"><span class="pl-pds">"</span>a<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>b<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>c<span class="pl-pds">"</span></span>);</pre></div>
<p>8. <strong>[Mandatory]</strong> The charset encoding of text files should be <em>UTF-8</em> and the characters of line breaks should be in <em>Unix</em> format, instead of <em>Windows</em> format.</p>
<p>9. <strong>[Recommended]</strong> It is unnecessary to align variables by several spaces.</p>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">int</span> a <span class="pl-k">=</span> <span class="pl-c1">3</span>;
<span class="pl-k">long</span> b <span class="pl-k">=</span> <span class="pl-c1">4L</span>;
<span class="pl-k">float</span> c <span class="pl-k">=</span> <span class="pl-c1">5F</span>;
<span class="pl-smi">StringBuffer</span> sb <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">StringBuffer</span>();</pre></div>
<blockquote>
<p>Note: It is cumbersome to insert several spaces to align the variables above.</p>
</blockquote>
<p>10. <strong>[Recommended]</strong> Use a single blank line to separate sections with the same logic or semantics.</p>
<blockquote>
<p>Note: It is unnecessary to use multiple blank lines to do that.</p>
</blockquote>
<h3><a id="user-content-oop-rules" class="anchor" aria-hidden="true" href="#oop-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>OOP Rules</h3>
<p>1. <strong>[Mandatory]</strong> A static field or method should be directly referred to by its class name instead of its corresponding object name.</p>
<p>2. <strong>[Mandatory]</strong> An overridden method from an interface or abstract class must be marked with <code>@Override</code> annotation.</p>
<blockquote>
<p>Counter example: For <code>getObject()</code> and <code>get0bject()</code>, the first one has a letter 'O', and the second one has a number '0'. To accurately determine whether the overriding is successful, an <code>@Override</code> annotation is necessary. Meanwhile, once the method signature in the abstract class is changed, the implementation class will report a compile-time error immediately.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> <em>varargs</em> is recommended only if all parameters are of the same type and semantics. Parameters with <code>Object</code> type should be avoided.</p>
<blockquote>
<p>Note: Arguments with the <em>varargs</em> feature must be at the end of the argument list. (Programming with the <em>varargs</em> feature is not recommended.)<br>
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-smi">User</span> getUsers(<span class="pl-smi">String</span> type, <span class="pl-smi">Integer</span><span class="pl-k">.</span><span class="pl-c1">..</span> ids);</pre></div>
<p>4. <strong>[Mandatory]</strong> Modifying the method signature is forbidden to avoid affecting the caller. A <code>@Deprecated</code> annotation with an explicit description of the new service is necessary when an interface is deprecated.</p>
<p>5. <strong>[Mandatory]</strong> Using a deprecated class or method is prohibited.</p>
<blockquote>
<p>Note: For example, <code>decode(String source, String encode)</code> should be used instead of the deprecated method <code>decode(String encodeStr)</code>. Once an interface has been deprecated, the interface provider has the obligation to provide a new one. At the same time, client programmers have  the obligation to use the new interface.</p>
</blockquote>
<p>6. <strong>[Mandatory]</strong> Since <code>NullPointerException</code> can possibly be thrown while calling the <em>equals</em> method of <code>Object</code>, <em>equals</em> should be invoked by a constant or an object that is definitely not <em>null</em>.</p>
<blockquote>
<p>Positive example:  <code>"test".equals(object);</code><br>
Counter example:  <code>object.equals("test");</code><br>
Note: <code>java.util.Objects#equals</code> (a utility class in JDK7) is recommended.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> Use the <code>equals</code> method, rather than reference equality '==', to compare primitive wrapper classes.</p>
<blockquote>
<p>Note: Consider this assignment: <code>Integer var = ?</code>. When it fits the range from -128 to 127, we can use <code>==</code> directly for a comparison. Because the <code>Integer</code> object will be generated by <code>IntegerCache.cache</code>, which reuses an existing object. Nevertheless, when it fits the complementary set of the former range, the <code>Integer</code> object will be allocated in the heap, which does not reuse an existing object. This is a pitfall. Hence the <code>equals</code> method is recommended.</p>
</blockquote>
<p>8. <strong>[Mandatory]</strong> Rules for using primitive data types and wrapper classes:<br>
  1) Members of a POJO class must be wrapper classes.<br>
  2) The return value and arguments of a RPC method must be wrapper classes.<br>
  3) <strong>[Recommended]</strong> Local variables should be primitive data types.<br>
  Note: In order to remind the consumer of explicit assignments, there are no initial values for members in a POJO class. As a consumer, you should check problems such as <code>NullPointerException</code> and warehouse entries for yourself.<br>
  Positive example: As the result of a database query may be <em>null</em>, assigning it to a primitive date type will cause a risk of <code>NullPointerException</code> because of autoboxing.<br>
  Counter example: Consider the output of a  transaction volume's amplitude, like <em>±x%</em>. As a primitive data, when it comes to a failure of calling a RPC service, the default return value: <em>0%</em> will be assigned, which is not correct. A hyphen like <em>-</em> should be assigned instead. Therefore, the <em>null</em> value of a wrapper class can represent additional information, such as a failure of calling a RPC service, an abnormal exit, etc.</p>
<p>9. <strong>[Mandatory]</strong> While defining POJO classes like DO, DTO, VO, etc., do not assign any default values to the members.</p>
<p>10. <strong>[Mandatory]</strong> To avoid a deserialization failure, do not change the <em>serialVersionUID</em> when a serialized class needs to be updated, such as adding some new members. If a completely incompatible update is needed, change the value of <em>serialVersionUID</em> in case of a confusion when deserialized.</p>
<blockquote>
<p>Note: The inconsistency of <em>serialVersionUID</em> may cause an <code>InvalidClassException</code> at runtime.</p>
</blockquote>
<p>11. <strong>[Mandatory]</strong> Business logic in constructor methods is prohibited. All initializations should be implemented in the <code>init</code> method.</p>
<p>12. <strong>[Mandatory]</strong> The <code>toString</code> method must be implemented in a POJO class. The <code>super.toString</code> method should be called in in the beginning of the implementation if the current class extends another POJO class.</p>
<blockquote>
<p>Note: We can call the <code>toString</code> method in a POJO directly to print property values in order to check the problem when a method throws an exception in runtime.</p>
</blockquote>
<p>13. <strong>[Recommended]</strong> When accessing an array generated by the split method in String using an index, make sure to check the last separator whether it is null to avoid <code>IndexOutOfBoundException</code>.</p>
<blockquote>
<p>Note: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">String</span> str <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>a,b,c,,<span class="pl-pds">"</span></span>;
<span class="pl-k">String</span>[] ary <span class="pl-k">=</span> str<span class="pl-k">.</span>split(<span class="pl-s"><span class="pl-pds">"</span>,<span class="pl-pds">"</span></span>);
<span class="pl-c"><span class="pl-c">//</span> The expected result exceeds 3. However it turns out to be 3.</span>
<span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(ary<span class="pl-k">.</span>length);  </pre></div>
<p>14. <strong>[Recommended]</strong> Multiple constructor methods or homonymous methods in a class should be put together for better readability.</p>
<p>15. <strong>[Recommended]</strong> The order of methods declared within a class is:<br>
<em>public or protected methods -&gt; private methods -&gt; getter/setter methods</em>.</p>
<blockquote>
<p>Note:  As the most concerned ones for consumers and providers, <em>public</em> methods should be put on the first screen. <em>Protected</em> methods are only cared for by the subclasses, but they have chances to be vital when it comes to Template Design Pattern. <em>Private</em> methods, the black-box approaches, basically are not significant to clients. <em>Getter/setter</em> methods of a Service or a DAO should be put at the end of the class implementation because of the low significance.</p>
</blockquote>
<p>16. <strong>[Recommended]</strong> For a <em>setter</em> method, the argument name should be the same as the field name. Implementations of business logics in <em>getter/setter</em> methods, which will increase difficulties of the troubleshooting, are not recommended.</p>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-smi">Integer</span> getData() {
    <span class="pl-k">if</span> (<span class="pl-c1">true</span>) {
        <span class="pl-k">return</span> data <span class="pl-k">+</span> <span class="pl-c1">100</span>; 
    } <span class="pl-k">else</span> {
        <span class="pl-k">return</span> data <span class="pl-k">-</span> <span class="pl-c1">100</span>;
    }
}</pre></div>
<p>17. <strong>[Recommended]</strong> Use the <code>append</code> method in <code>StringBuilder</code> inside a loop body when concatenating multiple strings.</p>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">String</span> str <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>start<span class="pl-pds">"</span></span>;
<span class="pl-k">for</span> (<span class="pl-k">int</span> i <span class="pl-k">=</span> <span class="pl-c1">0</span>; i <span class="pl-k">&lt;</span> <span class="pl-c1">100</span>; i<span class="pl-k">++</span>) {
    str <span class="pl-k">=</span> str <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">"</span>hello<span class="pl-pds">"</span></span>;
}</pre></div>
<blockquote>
<p>Note: According to the decompiled bytecode file, for each loop, it allocates a <code>StringBuilder</code> object, appends a string, and finally returns a <code>String</code> object via the <code>toString</code> method. This is a tremendous waste of memory.</p>
</blockquote>
<p>18. <strong>[Recommended]</strong> Keyword <em>final</em> should be used in the following situations:<br>
  1) A class which is not allow to be inherited, or a local variable not to be reassigned.<br>
  2) An argument which is not allow to be modified.<br>
  3) A method which is not allow to be overridden.</p>
<p>19. <strong>[Recommended]</strong> Be cautious to copy an object using the <code>clone</code> method in <code>Object</code>.</p>
<blockquote>
<p>Note: The default implementation of <code>clone</code> in <code>Object</code> is a shallow (not deep) copy, which copies fields as pointers to the same objects in memory.</p>
</blockquote>
<p>20. <strong>[Recommended]</strong> Define the access level of members in class with severe  restrictions:<br>
  1) Constructor methods must be <code>private</code> if an allocation using <code>new</code> keyword outside of the class is forbidden.<br>
  2) Constructor methods are not allowed to be <code>public</code> or <code>default</code> in a utility class.<br>
  3) Nonstatic class variables that are accessed from inheritants must be <code>protected</code>.<br>
  4) Nonstatic class variables that no one can access except the class that contains them must be <code>private</code>.<br>
  5) Static variables that no one can access except the class that contains them must be <code>private</code>.<br>
  6) Static variables should be considered in determining whether they are <code>final</code>.<br>
  7) Class methods that no one can access except the class that contains them must be <code>private</code>.<br>
  8) Class methods that are accessed from inheritants must be <code>protected</code>.</p>
<blockquote>
<p>Note:  We should strictly control the access for any classes, methods, arguments and variables. Loose access control causes harmful coupling of modules. Imagine the following situations. For a <code>private</code> class member, we can remove it as soon as we want. However, when it comes to a <code>public</code> class member, we have to think twice before any updates happen to it.</p>
</blockquote>
<h3><a id="user-content-collection" class="anchor" aria-hidden="true" href="#collection"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Collection</h3>
<p>1. <strong>[Mandatory]</strong> The usage of <em>hashCode</em> and <em>equals</em> should follow:<br>
  1) Override <em>hashCode</em> if <em>equals</em> is overridden.<br>
  2) These two methods must be overridden for elements of a <code>Set</code> since they are used to ensure that no duplicate object will be inserted in <code>Set</code>.<br>
  3) These two methods must be overridden for any object that is used as the key of <code>Map</code>.</p>
<blockquote>
<p>Note:  <code>String</code> can be used as the key of <code>Map</code> since <code>String</code> defines these two methods.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Do not add elements to collection objects returned by <code>keySet()</code>/<code>values()</code>/<code>entrySet()</code>, otherwise <code>UnsupportedOperationException</code> will be thrown.</p>
<p>3. <strong>[Mandatory]</strong> Do not add nor remove to/from immutable objects returned by methods in <code>Collections</code>, e.g. <code>emptyList()</code>/<code>singletonList()</code>.</p>
<blockquote>
<p>Counter example: Adding elements to <code>Collections.emptyList()</code> will throw <code>UnsupportedOperationException</code>.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> Do not cast <em>subList</em> in class <code>ArrayList</code>, otherwise  <code>ClassCastException</code> will be thrown: <code>java.util.RandomAccessSubList</code> cannot be cast to <code>java.util.ArrayList</code>.</p>
<blockquote>
<p>Note: <code>subList</code> of <code>ArrayList</code> is an inner class, which is a view of <code>ArrayList</code>. All operations on the <code>Sublist</code> will affect the original list.</p>
</blockquote>
<p>5. <strong>[Mandatory]</strong> When using <em>subList</em>, be careful when modifying the size of original list. It might cause <code>ConcurrentModificationException</code> when performing traversing, adding or deleting on the <em>subList</em>.</p>
<p>6. <strong>[Mandatory]</strong> Use <code>toArray(T[] array)</code> to convert a list to an array. The input array type should be the same as the list whose size is <code>list.size()</code>.</p>
<blockquote>
<p>Counter example:  Do not use <code>toArray</code> method without arguments. Since the return type is <code>Object[]</code>, <code>ClassCastException</code> will be thrown when casting it to a different array type.<br>
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre>		<span class="pl-k">List&lt;<span class="pl-smi">String</span>&gt;</span> list <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-k">ArrayList&lt;<span class="pl-smi">String</span>&gt;</span>(<span class="pl-c1">2</span>);
		list<span class="pl-k">.</span>add(<span class="pl-s"><span class="pl-pds">"</span>guan<span class="pl-pds">"</span></span>);
		list<span class="pl-k">.</span>add(<span class="pl-s"><span class="pl-pds">"</span>bao<span class="pl-pds">"</span></span>);		
		<span class="pl-k">String</span>[] array <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">String</span>[list<span class="pl-k">.</span>size()];
		array <span class="pl-k">=</span> list<span class="pl-k">.</span>toArray(array);</pre></div>
<blockquote>
<p>Note: When using <code>toArray</code> method with arguments, pass an input with the same size as the list.  If input array size is not large enough, the method will re-assign the size internally, and then return the address of new array. If the size is larger than needed, extra elements (<code>index[list.size()]</code> and later) will be set to <em>null</em>.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> Do not use methods which will modify the list after using <code>Arrays.asList</code> to convert array to list, otherwise methods like <em>add/remove/clear</em> will throw <code>UnsupportedOperationException</code>.</p>
<blockquote>
<p>Note: The result of <code>asList</code> is the inner class of <code>Arrays</code>, which does not implement methods to modify itself. <code>Arrays.asList</code> is only a transferred interface, data inside which is stored as an array.</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">String</span>[] str <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">String</span>[] { <span class="pl-s"><span class="pl-pds">"</span>a<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>b<span class="pl-pds">"</span></span> };
<span class="pl-k">List&lt;<span class="pl-smi">String</span>&gt;</span> list <span class="pl-k">=</span> <span class="pl-smi">Arrays</span><span class="pl-k">.</span>asList(str); </pre></div>
<p>Case 1: <code>list.add("c");</code> will throw a runtime exception.<br>
Case 2: <code>str[0]= "gujin";</code> <code>list.get(0)</code> will be modified.</p>
<p>8. <strong>[Mandatory]</strong> Method <code>add</code> cannot be used for generic wildcard with <code>&lt;? Extends T&gt;</code>, method <code>get</code> cannot be used with <code>&lt;? super T&gt;</code>, which probably goes wrong.</p>
<blockquote>
<p>Note: About PECS (Producer Extends Consumer Super) principle:</p>
</blockquote>
<ol>
<li><code>Extends</code> is suitable for frequently reading scenarios.</li>
<li><code>Super</code> is suitable for frequently inserting scenarios.</li>
</ol>
<p>9. <strong>[Mandatory]</strong> Do not remove or add elements to a collection in a <em>foreach</em> loop. Please use <code>Iterator</code> to remove an item. <code>Iterator</code> object should be synchronized when executing concurrent operations.</p>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">List&lt;<span class="pl-smi">String</span>&gt;</span> a <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-k">ArrayList&lt;<span class="pl-smi">String</span>&gt;</span>();
a<span class="pl-k">.</span>add(<span class="pl-s"><span class="pl-pds">"</span>1<span class="pl-pds">"</span></span>);
a<span class="pl-k">.</span>add(<span class="pl-s"><span class="pl-pds">"</span>2<span class="pl-pds">"</span></span>);
<span class="pl-k">for</span> (<span class="pl-smi">String</span> temp <span class="pl-k">:</span> a) {
    <span class="pl-k">if</span> (<span class="pl-s"><span class="pl-pds">"</span>1<span class="pl-pds">"</span></span><span class="pl-k">.</span>equals(temp)){
        a<span class="pl-k">.</span>remove(temp);
    }
}</pre></div>
<blockquote>
<p>Note:  If you try to replace "1" with "2", you will get an unexpected result.
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">Iterator&lt;<span class="pl-smi">String</span>&gt;</span> it <span class="pl-k">=</span> a<span class="pl-k">.</span>iterator();
<span class="pl-k">while</span> (it<span class="pl-k">.</span>hasNext()) {    
    <span class="pl-smi">String</span> temp <span class="pl-k">=</span>  it<span class="pl-k">.</span>next();             
    <span class="pl-k">if</span> (delete condition) {              
        it<span class="pl-k">.</span>remove();       
    }
}    </pre></div>
<p>10. <strong>[Mandatory]</strong> In JDK 7 and above version, <code>Comparator</code> should meet the three requirements listed below, otherwise <code>Arrays.sort</code> and <code>Collections.sort</code> will throw <code>IllegalArgumentException</code>.</p>
<blockquote>
<p>Note: <br>
  1) Comparing x,y and y,x should return the opposite result.<br>
  2) If x&gt;y and y&gt;z, then x&gt;z.<br>
  3) If x=y, then comparing x with z and comparing y with z should return the same result.<br>
Counter example: The program below cannot handle the case if o1 equals to o2, which might cause an exception in a real case:</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">new</span> <span class="pl-k">Comparator&lt;<span class="pl-smi">Student</span>&gt;</span>() {
    <span class="pl-k">@Override</span>
    <span class="pl-k">public</span> <span class="pl-k">int</span> <span class="pl-en">compare</span>(<span class="pl-smi">Student</span> <span class="pl-v">o1</span>, <span class="pl-smi">Student</span> <span class="pl-v">o2</span>) {
        <span class="pl-k">return</span> o1<span class="pl-k">.</span>getId() <span class="pl-k">&gt;</span> o2<span class="pl-k">.</span>getId() <span class="pl-k">?</span> <span class="pl-c1">1</span> <span class="pl-k">:</span> <span class="pl-k">-</span><span class="pl-c1">1</span>;
    }
}</pre></div>
<p>11. <strong>[Recommended]</strong> Set a size when initializing a collection if possible.</p>
<blockquote>
<p>Note: Better to use <code>ArrayList(int initialCapacity)</code> to initialize <code>ArrayList</code>.</p>
</blockquote>
<p>12. <strong>[Recommended]</strong> Use <code>entrySet</code> instead of <code>keySet</code> to traverse KV maps.</p>
<blockquote>
<p>Note: Actually, <code>keySet</code> iterates through the map twice, firstly convert to <code>Iterator</code> object, then get the value from the <code>HashMap</code> by key. <code>EntrySet</code> iterates only once and puts keys and values in the entry which is more efficient. Use <code>Map.foreach</code> method in JDK8.<br>
Positive example: <code>values()</code> returns a list including all values, <code>keySet()</code> returns a set including all values, <code>entrySet()</code> returns a k-v combined object.</p>
</blockquote>
<p>13. <strong>[Recommended]</strong> Carefully check whether a <em>k/v collection</em> can store <em>null</em> value, refer to the table below:</p>
<table>
<thead>
<tr>
<th>Collection</th>
<th>Key</th>
<th>Value</th>
<th>Super</th>
<th>Note</th>
</tr>
</thead>
<tbody>
<tr>
<td>Hashtable</td>
<td>Null is not allowed</td>
<td>Null is not allowed</td>
<td>Dictionary</td>
<td>Thread-safe</td>
</tr>
<tr>
<td>ConcurrentHashMap</td>
<td>Null is not allowed</td>
<td>Null is not allowed</td>
<td>AbstractMap</td>
<td>Segment lock</td>
</tr>
<tr>
<td>TreeMap</td>
<td>Null is not allowed</td>
<td>Null is allowed</td>
<td>AbstractMap</td>
<td>Thread-unsafe</td>
</tr>
<tr>
<td>HashMap</td>
<td>Null is allowed</td>
<td>Null is allowed</td>
<td>AbstractMap</td>
<td>Thread-unsafe</td>
</tr></tbody></table>
<blockquote>
<p>Counter example: Confused by <code>HashMap</code>, lots of people think <em>null</em> is allowed in <code>ConcurrentHashMap</code>. Actually,  <code>NullPointerException</code> will be thrown when putting in <em>null</em> value.</p>
</blockquote>
<p>14. <strong>[For Reference]</strong> Properly use sort and order of a collection to avoid negative influence of unsorted and unordered one.</p>
<blockquote>
<p>Note: <em>Sorted</em> means that its iteration follows  specific sorting rule. <em>Ordered</em> means the order of elements in each traverse is stable. e.g. <code>ArrayList</code> is ordered and unsorted, <code>HashMap</code> is unordered and unsorted, <code>TreeSet</code> is ordered and sorted.</p>
</blockquote>
<p>15. <strong>[For Reference]</strong> Deduplication operations could be performed quickly since set stores unique values only. Avoid using method <em>contains</em> of <code>List</code> to perform traverse, comparison and de-duplication.</p>
<h3><a id="user-content-concurrency" class="anchor" aria-hidden="true" href="#concurrency"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Concurrency</h3>
<p>1. <strong>[Mandatory]</strong> Thread-safe should be ensured when initializing singleton instance, as well as all methods in it.</p>
<blockquote>
<p>Note: Resource driven class, utility class and singleton factory class are all included.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> A meaningful thread name is helpful to trace the error information, so assign a name when creating threads or thread pools.</p>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">TimerTaskThread</span> <span class="pl-k">extends</span> <span class="pl-e">Thread</span> {
   	<span class="pl-k">public</span> <span class="pl-en">TimerTaskThread</span>() {
   		<span class="pl-c1">super</span><span class="pl-k">.</span>setName(<span class="pl-s"><span class="pl-pds">"</span>TimerTaskThread<span class="pl-pds">"</span></span>); 
   	    … 
   	}
}</pre></div>
<p>3. <strong>[Mandatory]</strong> Threads should be provided by thread pools. Explicitly creating threads is not allowed.</p>
<blockquote>
<p>Note: Using thread pool can reduce the time of creating and destroying thread and save system resource. If we do not use thread pools, lots of similar threads will be created which lead to "running out of memory" or over-switching problems.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> A thread pool should be created by <code>ThreadPoolExecutor</code> rather than <code>Executors</code>. These would make the parameters of the thread pool understandable. It would also reduce the risk of running out of system resource.</p>
<blockquote>
<p>Note: Below are the problems created by usage of <code>Executors</code> for thread pool creation:<br>
  1) <code>FixedThreadPool</code> and <code>SingleThreadPool</code>:<br>
  Maximum request queue size <code>Integer.MAX_VALUE</code>. A large number of requests might cause OOM.<br>
  2) <code>CachedThreadPool</code> and <code>ScheduledThreadPool</code>:<br>
  The number of threads which are allowed to be created is <code>Integer.MAX_VALUE</code>. Creating too many threads might lead to OOM.</p>
</blockquote>
<p>5. <strong>[Mandatory]</strong> <code>SimpleDateFormat</code> is unsafe, do not define it as a <em>static</em> variable. If have to, lock or <code>DateUtils</code> class must be used.</p>
<blockquote>
<p>Positive example: Pay attention to thread-safety when using <code>DateUtils</code>. It is recommended to use as below:</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">private</span> <span class="pl-k">static</span> <span class="pl-k">final</span> <span class="pl-k">ThreadLocal&lt;<span class="pl-smi">DateFormat</span>&gt;</span> df <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-k">ThreadLocal&lt;<span class="pl-smi">DateFormat</span>&gt;</span>() {  
   <span class="pl-k">@Override</span>  
   <span class="pl-k">protected</span> <span class="pl-smi">DateFormat</span> <span class="pl-en">initialValue</span>() {  
       <span class="pl-k">return</span> <span class="pl-k">new</span> <span class="pl-smi">SimpleDateFormat</span>(<span class="pl-s"><span class="pl-pds">"</span>yyyy-MM-dd<span class="pl-pds">"</span></span>);  
   }  
};  </pre></div>
<blockquote>
<p>Note: In JDK8, <code>Instant</code> can be used to replace <code>Date</code>, <code>Calendar</code> is replaced by <code>LocalDateTime</code>, <code>Simpledateformatter</code> is replaced by <code>DateTimeFormatter</code>.</p>
</blockquote>
<p>6. <strong>[Mandatory]</strong> <code>remove()</code> method must be implemented by <code>ThreadLocal</code> variables, especially when using thread pools in which threads are often reused. Otherwise, it may affect subsequent business logic and cause unexpected problems such as memory leak.</p>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre>objectThreadLocal<span class="pl-k">.</span>set(someObject);
<span class="pl-k">try</span> {
    <span class="pl-c1">...</span>
} <span class="pl-k">finally</span> {
    objectThreadLocal<span class="pl-k">.</span>remove();
}</pre></div>
<p>7. <strong>[Mandatory]</strong> In highly concurrent scenarios, performance of <code>Lock</code> should be considered in synchronous calls. A block lock is better than a method lock. An object lock is better than a class lock.</p>
<p>8. <strong>[Mandatory]</strong> When adding locks to multiple resources, tables in the database and objects at the same time, locking sequence should be kept consistent to avoid deadlock.</p>
<blockquote>
<p>Note:  If thread 1 does update after adding lock to table A, B, C accordingly, the lock sequence of thread 2 should also be A, B, C, otherwise deadlock might happen.</p>
</blockquote>
<p>9. <strong>[Mandatory]</strong> A lock needs to be used to avoid update failure when modifying one record concurrently. Add lock either in application layer, in cache, or add optimistic lock in the database by using version as update stamp.</p>
<blockquote>
<p>Note: If access confliction probability is less than 20%, recommend to use optimistic lock, otherwise use pessimistic lock. Retry number of optimistic lock should be no less than 3.</p>
</blockquote>
<p>10. <strong>[Mandatory]</strong> Run multiple <code>TimeTask</code> by using <code>ScheduledExecutorService</code> rather than <code>Timer</code> because <code>Timer</code> will kill all running threads in case of failing to catch exceptions.</p>
<p>11. <strong>[Recommended]</strong> When using <code>CountDownLatch</code> to convert asynchronous operations to synchronous ones, each thread must call <code>countdown</code> method before quitting. Make sure to catch any exception during thread running, to let <code>countdown</code> method be  executed. If main thread cannot reach <code>await</code> method, program will return until timeout.</p>
<blockquote>
<p>Note: Be careful, exception thrown by sub-thread cannot be caught by main thread.</p>
</blockquote>
<p>12. <strong>[Recommended]</strong> Avoid using <code>Random</code> instance by multiple threads. Although it is safe to share this instance, competition on the same seed will damage performance.</p>
<blockquote>
<p>Note: <code>Random</code> instance includes instances of <code>java.util.Random</code> and <code>Math.random()</code>.<br>
Positive example: After JDK7, API <code>ThreadLocalRandom</code> can be used directly. But before JDK7, instance needs to be created in each thread.</p>
</blockquote>
<p>13. <strong>[Recommended]</strong> In concurrent scenarios, one easy solution to optimize the  lazy initialization problem by using double-checked locking  (referred to The Double-checked locking is broken Declaration), is to declare the object type as <code>volatile</code>.</p>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">class</span> <span class="pl-en">Foo</span> { 
    <span class="pl-k">private</span> <span class="pl-smi">Helper</span> helper <span class="pl-k">=</span> <span class="pl-c1">null</span>;
    <span class="pl-k">public</span> <span class="pl-smi">Helper</span> <span class="pl-en">getHelper</span>() {
        <span class="pl-k">if</span> (helper <span class="pl-k">==</span> <span class="pl-c1">null</span>) {
            <span class="pl-k">synchronized</span>(<span class="pl-c1">this</span>) {
                <span class="pl-k">if</span> (helper <span class="pl-k">==</span> <span class="pl-c1">null</span>) 
                helper <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">Helper</span>();
            }   
        } 
        <span class="pl-k">return</span> helper;
    }
    <span class="pl-c"><span class="pl-c">//</span> other functions and members...</span>
}</pre></div>
<p>14. <strong>[For Reference]</strong> <code>volatile</code> is used to solve the problem of invisible memory in multiple threads. <em>Write-Once-Read-Many</em> can solve variable synchronization problem. But <em>Write-Many</em> cannot settle thread safe problem. For <code>count++</code>, use below example:　</p>
<div class="highlight highlight-source-java"><pre><span class="pl-smi">AtomicInteger</span> count <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">AtomicInteger</span>(); 
count<span class="pl-k">.</span>addAndGet(<span class="pl-c1">1</span>); </pre></div>
<blockquote>
<p>Note: In JDK8, <code>LongAdder</code> is recommended which reduces retry times of optimistic lock and has better performance than <code>AtomicLong</code>.</p>
</blockquote>
<p>15. <strong>[For Reference]</strong> Resizing <code>HashMap</code> when its capacity is not enough might cause dead link and high CPU usage because of high-concurrency. Avoid this risk in development.</p>
<p>16. <strong>[For Reference]</strong> <code>ThreadLocal</code> cannot solve update problems of shared object. It is recommended to use a <em>static</em> <code>ThreadLocal</code> object which is shared by all operations in the same thread.</p>
<h3><a id="user-content-flow-control-statements" class="anchor" aria-hidden="true" href="#flow-control-statements"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Flow Control Statements</h3>
<p>1. <strong>[Mandatory]</strong> In a <code>switch</code> block, each case should be finished by <em>break/return</em>. If not, a note should be included to describe at which case it will stop. Within every <code>switch</code> block, a default statement must be present, even if it is empty.</p>
<p>2. <strong>[Mandatory]</strong> Braces are used with <em>if</em>, <em>else</em>, <em>for</em>, <em>do</em> and <em>while</em> statements, even if the body contains only a single statement. Avoid using the following example:</p>
<div class="highlight highlight-source-java"><pre>    <span class="pl-k">if</span> (condition) statements; </pre></div>
<p>3. <strong>[Recommended]</strong> Use <code>else</code> as less as possible, <code>if-else</code> statements could be replaced by:</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">if</span> (condition) {
    <span class="pl-c1">...</span>
    <span class="pl-k">return</span> obj;  
}  
<span class="pl-c"><span class="pl-c">//</span> other logic codes in else could be moved here</span></pre></div>
<blockquote>
<p>Note:  If statements like <code>if()...else if()...else...</code> have to be used to express the logic, <strong>[Mandatory]</strong> nested conditional level should not be more than three.<br>
Positive example:  <code>if-else</code> code with over three nested conditional levels can be replaced by <em>guard statements</em> or <em>State Design Pattern</em>. Example of <em>guard statement</em>:</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">void</span> today() {
    <span class="pl-k">if</span> (isBusy()) {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Change time.<span class="pl-pds">"</span></span>);
        <span class="pl-k">return</span>;
    }

    <span class="pl-k">if</span> (isFree()) {
        <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Go to travel.<span class="pl-pds">"</span></span>);
        <span class="pl-k">return</span>;
    }

    <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>Stay at home to learn Alibaba Java Coding Guidelines.<span class="pl-pds">"</span></span>);
    <span class="pl-k">return</span>;
}</pre></div>
<p>4. <strong>[Recommended]</strong> Do not use complicated statements in conditional statements (except for frequently used methods like <em>getXxx/isXxx</em>). Use <em>boolean</em> variables to store results of complicated statements temporarily will increase the code's readability.</p>
<blockquote>
<p>Note: Logic within many <code>if</code> statements are very complicated. Readers need to analyze the final results of the conditional expression to decide what statement will be executed in certain conditions.<br>
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-c"><span class="pl-c">//</span> please refer to the pseudo-code as follows </span>
<span class="pl-k">boolean</span> existed <span class="pl-k">=</span> (file<span class="pl-k">.</span>open(fileName, <span class="pl-s"><span class="pl-pds">"</span>w<span class="pl-pds">"</span></span>) <span class="pl-k">!=</span> <span class="pl-c1">null</span>) <span class="pl-k">&amp;&amp;</span> (<span class="pl-c1">...</span>) <span class="pl-k">||</span> (<span class="pl-c1">...</span>);
<span class="pl-k">if</span> (existed) {
    <span class="pl-c1">...</span>
}  </pre></div>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">if</span> ((file<span class="pl-k">.</span>open(fileName, <span class="pl-s"><span class="pl-pds">"</span>w<span class="pl-pds">"</span></span>) <span class="pl-k">!=</span> <span class="pl-c1">null</span>) <span class="pl-k">&amp;&amp;</span> (<span class="pl-c1">...</span>) <span class="pl-k">||</span> (<span class="pl-c1">...</span>)) {
    <span class="pl-c1">...</span>
}</pre></div>
<p>5. <strong>[Recommended]</strong> Performance should be considered when loop statements are used. The following operations are better to be processed outside the loop statement, including object and variable declaration, database connection, <code>try-catch</code> statements.</p>
<p>6. <strong>[Recommended]</strong> Size of input parameters should be checked, especially for batch operations.</p>
<p>7. <strong>[For Reference]</strong> Input parameters should be checked in following scenarios:<br>
  1) Low-frequency implemented methods.<br>
  2) Overhead of parameter checking could be ignored in long-time execution methods, but if illegal parameters lead to exception, the loss outweighs the gain. Therefore, parameter checking is still recommended in long-time execution methods.<br>
  3) Methods that needs extremely high stability or availability.<br>
  4) Open API methods, including RPC/API/HTTP.<br>
  5) Authority related methods.</p>
<p>8. <strong>[For Reference]</strong> Cases that input parameters do not require validation:<br>
  1) Methods very likely to be implemented in loops. A note should be included informing that parameter check should be done externally.<br>
  2) Methods in bottom layers are very frequently called so generally do not need to be checked. e.g. If <em>DAO</em> layer and <em>Service</em> layer is deployed in the same server, parameter check in <em>DAO</em> layer can be omitted.<br>
  3) <em>Private</em> methods that can only be implemented internally, if all parameters are checked or manageable.</p>
<h3><a id="user-content-code-comments" class="anchor" aria-hidden="true" href="#code-comments"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Code Comments</h3>
<p>1. <strong>[Mandatory]</strong> <em>Javadoc</em> should be used for classes, class variables and methods. The format should be '/** comment **/', rather than '// xxx'.</p>
<blockquote>
<p>Note:  In IDE, <em>Javadoc</em> can be seen directly when hovering, which is a good way to improve efficiency.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Abstract methods (including methods in interface) should be commented by <em>Javadoc</em>. <em>Javadoc</em> should include method instruction, description of parameters, return values and possible exceptions.</p>
<p>3. <strong>[Mandatory]</strong> Every class should include information of author(s) and date.</p>
<p>4. <strong>[Mandatory]</strong> Single line comments in a method should be put above the code to be commented, by using <code>//</code> and multiple lines by using <code>/* */</code>. Alignment for comments should be noticed carefully.</p>
<p>5. <strong>[Mandatory]</strong> All enumeration type fields should be commented as <em>Javadoc</em> style.</p>
<p>6. <strong>[Recommended]</strong> Local language can be used in comments if English cannot describe the problem properly. Keywords and proper nouns should be kept in English.</p>
<blockquote>
<p>Counter example: To explain "TCP connection overtime" as "Transmission Control Protocol connection overtime" only makes it more difficult to understand.</p>
</blockquote>
<p>7. <strong>[Recommended]</strong> When code logic changes, comments need to be updated at the same time, especially for the changes of parameters, return value, exception and core logic.</p>
<p>8. <strong>[For Reference]</strong> Notes need to be added when commenting out code.</p>
<blockquote>
<p>Note:  If the code is likely to be recovered later, a reasonable explanation needs to be added. If not, please delete directly because code history will be recorded by <em>svn</em> or <em>git</em>.</p>
</blockquote>
<p>9. <strong>[For Reference]</strong> Requirements for comments:<br>
  1) Be able to represent design ideas and code logic accurately.<br>
  2) Be able to represent business logic and help other programmers understand quickly. A large section of code without any comment is a disaster for readers. Comments are written for both oneself and other people. Design ideas can be quickly recalled even after a long time. Work can be quickly taken over by other people when needed.</p>
<p>10. <strong>[For Reference]</strong> Proper naming and clear code structure are self-explanatory. Too many comments need to be avoided because it may cause too much work on updating if code logic changes.</p>
<blockquote>
<p>Counter example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-c"><span class="pl-c">//</span> put elephant into fridge</span>
put(elephant, fridge);  </pre></div>
<p>The name of method and parameters already represent what does the method do, so there is no need to add extra comments.</p>
<p>11. <strong>[For Reference]</strong> Tags in comments (e.g. TODO, FIXME) need to contain author and time. Tags need to be handled and cleared in time by scanning frequently. Sometimes online breakdown is caused by these unhandled tags.<br>
  1) TODO: TODO means the logic needs to be done, but not finished yet. Actually,  TODO is a member of <em>Javadoc</em>, although it is not realized in <em>Javadoc</em> yet, but has already been widely used. TODO can only be used in class, interface and methods, since it is a <em>Javadoc</em> tag.<br>
  2) FIXME: FIXME is used to represent that the code logic is not correct or does not work, should be fixed in time.</p>
<h3><a id="user-content-other" class="anchor" aria-hidden="true" href="#other"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Other</h3>
<p>1. <strong>[Mandatory]</strong> When using regex, precompile needs to be done in order to increase the matching performance.</p>
<blockquote>
<p>Note:  Do not define <code>Pattern pattern = Pattern.compile(.);</code> within method body.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> When using attributes of POJO in velocity, use attribute names directly. Velocity engine will invoke <code>getXxx()</code> of POJO automatically. In terms of <em>boolean</em> attributes, velocity engine will invoke <code>isXxx()</code> (Do not use <em>is</em> as prefix when naming boolean attributes).</p>
<blockquote>
<p>Note: For wrapper class <code>Boolean</code>, velocity engine will invoke <code>getXxx()</code> first.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Variables must add exclamatory mark when passing to velocity engine from backend, like $!{var}.</p>
<blockquote>
<p>Note: If attribute is <em>null</em> or does not exist, ${var} will be shown directly on web pages.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> The return type of <code>Math.random()</code> is double, value range is <em>0&lt;=x&lt;1</em> (0 is possible). If a random integer is required, do not multiply x by 10 then round the result. The correct way is to use <code>nextInt</code> or <code>nextLong</code> method which belong to Random Object.</p>
<p>5. <strong>[Mandatory]</strong> Use <code>System.currentTimeMillis()</code> to get the current millisecond. Do not use <code>new Date().getTime()</code>.</p>
<blockquote>
<p>Note: In order to get a more accurate time, use <code>System.nanoTime()</code>. In JDK8, use <code>Instant</code> class to deal with situations like time statistics.</p>
</blockquote>
<p>6. <strong>[Recommended]</strong> It is better not to contain variable declaration, logical symbols or any complicated logic in velocity template files.</p>
<p>7. <strong>[Recommended]</strong> Size needs to be specified when initializing any data structure if possible, in order to avoid memory issues caused by unlimited growth.</p>
<p>8. <strong>[Recommended]</strong> Codes or configuration that is noticed to be obsoleted should be resolutely removed from projects.</p>
<blockquote>
<p>Note: Remove obsoleted codes or configuration in time to avoid code redundancy.<br>
Positive example: For codes which are temporarily removed and likely to be reused, use <strong><code>///</code></strong> to add a reasonable note.</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> hello() {
    <span class="pl-c"><span class="pl-c">//</span>/ Business is stopped temporarily by the owner.</span>
    <span class="pl-c"><span class="pl-c">//</span> Business business = new Business();</span>
    <span class="pl-c"><span class="pl-c">//</span> business.active();</span>
    <span class="pl-smi">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s"><span class="pl-pds">"</span>it's finished<span class="pl-pds">"</span></span>);
}</pre></div>
<h2><a id="user-content-2-exception-and-logs" class="anchor" aria-hidden="true" href="#2-exception-and-logs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Exception and Logs</h2>
<h3><a id="user-content-exception" class="anchor" aria-hidden="true" href="#exception"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exception</h3>
<p>1. <strong>[Mandatory]</strong> Do not catch <em>Runtime</em> exceptions defined in <em>JDK</em>, such as <code>NullPointerException</code> and <code>IndexOutOfBoundsException</code>. Instead, pre-check is recommended whenever possible.</p>
<blockquote>
<p>Note: Use try-catch only if it is difficult to deal with pre-check, such as <code>NumberFormatException</code>.<br>
Positive example: <code>if (obj != null) {...}</code><br>
Counter example:  <code>try { obj.method() } catch(NullPointerException e){…}</code></p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Never use exceptions for ordinary control flow. It is ineffective and unreadable.</p>
<p>3. <strong>[Mandatory]</strong> It is irresponsible to use a try-catch on a big chunk of code. Be clear about the stable and unstable code when using try-catch. The stable code that means no exception will throw. For the unstable code, catch as specific as possible for exception handling.</p>
<p>4. <strong>[Mandatory]</strong> Do not suppress or ignore exceptions. If you do not want to handle it, then re-throw it. The top layer must handle the exception and translate it into what the user can understand.</p>
<p>5. <strong>[Mandatory]</strong> Make sure to invoke the rollback if a method throws an Exception.</p>
<p>6. <strong>[Mandatory]</strong> Closeable resources (stream, connection, etc.) must be handled in <em>finally</em> block. Never throw any exception from a <em>finally</em> block.</p>
<blockquote>
<p>Note: Use the <em>try-with-resources</em> statement to safely handle closeable resources (Java 7+).</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> Never use <em>return</em> within a <em>finally</em> block. A <em>return</em> statement in a <em>finally</em> block will cause exceptions or result in a discarded return value in the <em>try-catch</em> block.</p>
<p>8. <strong>[Mandatory]</strong> The <em>Exception</em> type to be caught needs to be the same class or superclass of the type that has been thrown.</p>
<p>9. <strong>[Recommended]</strong> The return value of a method can be <em>null</em>. It is not mandatory to return an empty collection or object. Specify in <em>Javadoc</em> explicitly when the method might return <em>null</em>. The caller needs to make a <em>null</em> check to prevent <code>NullPointerException</code>.</p>
<blockquote>
<p>Note: It is caller's responsibility to check the return value, as well as to consider the possibility that remote call fails or other runtime exception occurs.</p>
</blockquote>
<p>10. <strong>[Recommended]</strong> One of the most common errors is <code>NullPointerException</code>. Pay attention to the following situations:<br>
  1) If the return type is primitive, return a value of wrapper class may cause <code>NullPointerException</code>.<br>
    Counter example: <code>public int f() { return Integer }</code> Unboxing a <em>null</em> value will throw a <code>NullPointerException</code>.<br>
  2) The return value of a database query might be <em>null</em>.<br>
  3) Elements in collection may be <em>null</em>, even though <code>Collection.isEmpty()</code> returns <em>false</em>.<br>
  4) Return values from an RPC might be <em>null</em>.<br>
  5) Data stored in sessions might by <em>null</em>.<br>
  6) Method chaining, like <code>obj.getA().getB().getC()</code>, is likely to cause <code>NullPointerException</code>.<br>
    Positive example: Use <code>Optional</code> to avoid null check and NPE (Java 8+).</p>
<p>11. <strong>[Recommended]</strong> Use "throw exception" or "return error code". For HTTP or open API providers, "error code" must be used. It is recommended to throw exceptions inside an application. For cross-application RPC calls, result is preferred by encapsulating <em>isSuccess</em>, <em>error code</em> and brief error messages.</p>
<blockquote>
<p>Note: Benefits to return Result for the RPC methods:<br>
  1) Using the 'throw exception' method will occur a runtime error if the exception is not caught.<br>
  2) If stack information it not attached, allocating custom exceptions with simple error message is not helpful to solve the problem. If stack information is attached, data serialization and transmission performance loss are also problems when frequent error occurs.</p>
</blockquote>
<p>12. <strong>[Recommended]</strong> Do not throw <code>RuntimeException</code>, <code>Exception</code>, or <code>Throwable</code> directly. It is recommended to use well defined custom exceptions such as <code>DAOException</code>, <code>ServiceException</code>, etc.</p>
<p>13. <strong>[For Reference]</strong> Avoid duplicate code (Do not Repeat Yourself, also known as DRY principle).</p>
<blockquote>
<p>Note: Copying and pasting code arbitrarily will inevitably lead to duplicated code. If you keep logic in one place, it is easier to change when needed. If necessary, extract common codes to methods, abstract classes or even shared modules.<br>
Positive example: For a class with a number of public methods that validate parameters in the same way, it is better to extract a method like:</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">private</span> <span class="pl-k">boolean</span> checkParam (<span class="pl-c1">DTO</span> dto) {
    <span class="pl-c1">...</span>
}</pre></div>
<h3><a id="user-content-logs" class="anchor" aria-hidden="true" href="#logs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Logs</h3>
<p>1. <strong>[Mandatory]</strong> Do not use API in log system (Log4j, Logback) directly. API in log framework SLF4J is recommended to use instead, which uses <em>Facade</em> pattern and is conducive to keep log processing consistent.</p>
<div class="highlight highlight-source-java"><pre><span class="pl-k">import</span> <span class="pl-smi">org.slf4j.Logger</span>; 
<span class="pl-k">import</span> <span class="pl-smi">org.slf4j.LoggerFactory</span>;
<span class="pl-k">private</span> <span class="pl-k">static</span> <span class="pl-k">final</span> <span class="pl-smi">Logger</span> logger <span class="pl-k">=</span> <span class="pl-smi">LoggerFactory</span><span class="pl-k">.</span>getLogger(<span class="pl-smi">Abc</span><span class="pl-k">.</span>class); </pre></div>
<p>2. <strong>[Mandatory]</strong> Log files need to be kept for at least 15 days because some kinds of exceptions happen weekly.</p>
<p>3. <strong>[Mandatory]</strong> Naming conventions of extended logs of an Application (such as RBI, temporary monitoring, access log, etc.):<br>
<em>appName_logType_logName.log</em><br>
<em>logType</em>: Recommended classifications are <em>stats</em>, <em>desc</em>, <em>monitor</em>, <em>visit</em>, etc.<br>
<em>logName</em>: Log description.<br>
Benefits of this scheme: The file name shows what application the log belongs to, type of the log and what purpose is the log used for. It is also conducive for classification and search.</p>
<blockquote>
<p>Positive example: Name of the log file for monitoring the timezone conversion exception in <em>mppserver</em> application: <em>mppserver_monitor_timeZoneConvert.log</em><br>
Note: It is recommended to classify logs. Error logs and business logs should be stored separately as far as possible. It is not only easy for developers to view, but also convenient for system monitoring.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> Logs at <em>TRACE / DEBUG / INFO</em> levels must use either conditional outputs or placeholders.</p>
<blockquote>
<p>Note: <code>logger.debug ("Processing trade with id: " + id + " symbol: " + symbol);</code> If the log level is warn, the above log will not be printed. However, it will perform string concatenation operator. <code>toString()</code> method of <em>symbol</em> will be called, which is a waste of system resources.<br>
Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">if</span> (logger<span class="pl-k">.</span>isDebugEnabled()) { 
    logger<span class="pl-k">.</span>debug(<span class="pl-s"><span class="pl-pds">"</span>Processing trade with id: <span class="pl-pds">"</span></span> <span class="pl-k">+</span> id <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">"</span> symbol: <span class="pl-pds">"</span></span> <span class="pl-k">+</span> symbol); 
}     </pre></div>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre>logger<span class="pl-k">.</span>debug(<span class="pl-s"><span class="pl-pds">"</span>Processing trade with id: {} and symbol : {} <span class="pl-pds">"</span></span>, id, symbol);</pre></div>
<p>5. <strong>[Mandatory]</strong> Ensure that additivity attribute of a Log4j logger is set to <em>false</em>, in order to avoid redundancy and save disk space.</p>
<blockquote>
<p>Positive example: 
<code>&lt;logger name="com.taobao.ecrm.member.config" additivity="false" \&gt;</code></p>
</blockquote>
<p>6. <strong>[Mandatory]</strong> The exception information should contain two types of information: the context information and the exception stack. If you do not want to handle the exception, re-throw it.</p>
<blockquote>
<p>Positive example: </p>
</blockquote>
<div class="highlight highlight-source-java"><pre>logger<span class="pl-k">.</span>error(various parameters or objects toString <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">"</span>_<span class="pl-pds">"</span></span> <span class="pl-k">+</span> e<span class="pl-k">.</span>getMessage(), e);</pre></div>
<p>7. <strong>[Recommended]</strong> Carefully record logs. Use <em>Info</em> level selectively and do not use <em>Debug</em> level in production environment. If <em>Warn</em> is used to record business behavior, please pay attention to the size of logs. Make sure the server disk is not over-filled, and remember to delete these logs in time.</p>
<blockquote>
<p>Note:  Outputting a large number of invalid logs will have a certain impact on system performance, and is not conducive to rapid positioning problems. Please think about the log: do you really have these logs? What can you do to see this log? Is it easy to troubleshoot problems?</p>
</blockquote>
<p>8. <strong>[Recommended]</strong> Level <em>Warn</em> should be used to record invalid parameters, which is used to track data when problem occurs. Level <em>Error</em> only records the system logic error, abnormal and other important error messages.</p>
<h2><a id="user-content-3-mysql-rules" class="anchor" aria-hidden="true" href="#3-mysql-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. MySQL Rules</h2>
<h3><a id="user-content-table-schema-rules" class="anchor" aria-hidden="true" href="#table-schema-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Table Schema Rules</h3>
<p>1. <strong>[Mandatory]</strong> Columns expressing the concept of <em>True</em> or <em>False</em>, must be named as <em>is_xxx</em>, whose data type should be <em>unsigned tinyint</em> (1 is <em>True</em>, 0 is <em>False</em>).</p>
<blockquote>
<p>Note:  All columns with non-negative values must be <em>unsigned</em>.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Names of tables and columns must consist of lower case letters, digits or underscores. Names starting with digits and names which contain only digits (no other characters) in between two underscores are not allowed. Columns should be named cautiously, as it is costly to change column names and cannot be released in pre-release environment.</p>
<blockquote>
<p>Positive example: <em>getter_admin, task_config, level3_name</em><br>
Counter example:  <em>GetterAdmin, taskConfig, level_3_name</em></p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Plural nouns are not allowed as table names.</p>
<p>4. <strong>[Mandatory]</strong> Keyword, such as <em>desc</em>, <em>range</em>, <em>match</em>, <em>delayed</em>, etc., should not be used. It can be referenced from MySQL official document.</p>
<p>5. <strong>[Mandatory]</strong> The name of primary key index should be prefixed with <em>pk_</em>, followed by column name; Unique index should be named by prefixing its column name with <em>uk_</em>; And normal index should be formatted as <em>idx_[column_name]</em>.</p>
<blockquote>
<p>Note:  <em>pk</em> means primary key, <em>uk</em> means  unique key, and <em>idx</em> is short for index.</p>
</blockquote>
<p>6. <strong>[Mandatory]</strong> Decimals should be typed as <em>decimal</em>. <em>float</em> and <em>double</em> are not allowed.</p>
<blockquote>
<p>Note:  It may have precision loss when float and double numbers are stored, which in turn may lead to incorrect data comparison result. It is recommended to store integral and fractional parts separately when data range to be stored is beyond the range covered by decimal type.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> Use <em>char</em> if lengths of information to be stored in that column are almost the same.</p>
<p>8. <strong>[Mandatory]</strong> The length of <em>varchar</em> should not exceed 5000, otherwise it should be defined as <code>text</code>. It is better to store them in a separate table in order to avoid its effect on indexing efficiency of other columns.</p>
<p>9. <strong>[Mandatory]</strong> A table must include three columns as following: <em>id</em>, <em>gmt_create</em> and <em>gmt_modified</em>.</p>
<blockquote>
<p>Note:  <em>id</em> is the primary key, which is <em>unsigned bigint</em> and self-incrementing with step length of 1. The type of <em>gmt_create</em> and <em>gmt_modified</em> should be <em>DATE_TIME</em>.</p>
</blockquote>
<p>10. <strong>[Recommended]</strong> It is recommended to define table name as <em>[table_business_name]_[table_purpose]</em>.</p>
<blockquote>
<p>Positive example:   <em>tiger_task</em>  /  <em>tiger_reader</em>  / <em>mpp_config</em></p>
</blockquote>
<p>11. <strong>[Recommended]</strong> Try to define database name same with the application name.</p>
<p>12. <strong>[Recommended]</strong> Update column comments once column meaning is changed or new possible status values are added.</p>
<p>13. <strong>[Recommended]</strong> Some appropriate columns may be stored in multiple tables redundantly to improve search performance, but consistency must be concerned. Redundant columns should not be:<br>
  1) Columns with frequent modification.<br>
  2) Columns typed with very long <em>varchar</em> or <em>text</em>.</p>
<blockquote>
<p>Positive example:  Product category names are short, frequently used and with almost never changing/fixed values. They may be stored redundantly in relevant tables to avoid joined queries.</p>
</blockquote>
<p>14. <strong>[Recommended]</strong> Database sharding may only be recommended when there are more than 5 million rows in a single table or table capacity exceeds 2GB.</p>
<blockquote>
<p>Note: Please do not shard during table creation if anticipated data quantity is not to reach this grade.</p>
</blockquote>
<p>15. <strong>[For Reference]</strong> Appropriate <em>char</em> column length not only saves database and index storing space, but also improves query efficiency.</p>
<blockquote>
<p>Positive example:  Unsigned types could avoid storing negative values mistakenly, but also may cover bigger data representative range.</p>
</blockquote>
<table>
<thead>
<tr>
<th>Object</th>
<th>Age</th>
<th>Recommended data type</th>
<th>Range</th>
</tr>
</thead>
<tbody>
<tr>
<td>human</td>
<td>within 150 years old</td>
<td>unsigned tinyint</td>
<td>unsigned integers: 0 to 255</td>
</tr>
<tr>
<td>turtle</td>
<td>hundreds years old</td>
<td>unsigned smallint</td>
<td>unsigned integers: 0 to 65,535</td>
</tr>
<tr>
<td>dinosaur <br> fossil</td>
<td>tens of millions years old</td>
<td>unsigned int</td>
<td>unsigned integers: <br> 0 to around 4.29 billion</td>
</tr>
<tr>
<td>sun</td>
<td>around 5 billion years old</td>
<td>unsigned bigint</td>
<td>unsigned integers: 0 to around 10^19</td>
</tr></tbody></table>
<h3><a id="user-content-index-rules" class="anchor" aria-hidden="true" href="#index-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Index Rules</h3>
<p>1. <strong>[Mandatory]</strong> Unique index should be used if business logic is applicable.</p>
<blockquote>
<p>Note:  Negative impact of unique indices on insert efficiency is neglectable, but it improves query speed significantly. Additionally, even if complete check is done at the application layer, as per Murphy's Law, dirty data might still be produced, as long as there is no unique index.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> <em>JOIN</em> is not allowed if more than three tables are involved. Columns to be joined must be with absolutely similar data types. Make sure that  columns to be joined are indexed.</p>
<blockquote>
<p>Note: Indexing and SQL performance should be considered even if only 2 tables are joined.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Index length must be specified when adding index on <em>varchar</em> columns. The index length should be set according to the distribution of data.</p>
<blockquote>
<p>Note: Normally for <em>char</em> columns, an index with the length of 20 can distinguish more than 90% data, which is calculated by <em>count(distinct left(column_name, index_length)) / count(</em>)*.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> <em>LIKE '%...'</em> or <em>LIKE '%...%'</em> are not allowed when searching with pagination. Search engine can be used if it is really needed.</p>
<blockquote>
<p>Note: Index files have B-Tree's <em>left most prefix matching</em> characteristic. Index cannot be applied if left prefix value is not determined.</p>
</blockquote>
<p>5. <strong>[Recommended]</strong> Make use of the index order when using <em>ORDER BY</em> clauses. The last columns of <em>ORDER BY</em> clauses should be at the end of a composite index. The reason is to avoid the <em>file_sort</em> issue, which affects the query performance.</p>
<blockquote>
<p>Positive example:  <em>where a=? and b=? order by c;</em> Index is: <em>a_b_c</em>      <br>
Counter example: The index order will not take effect if the query condition contains a range, e.g., <em>where a&gt;10 order by b;</em> Index <em>a_b</em> cannot be activated.</p>
</blockquote>
<p>6. <strong>[Recommended]</strong> Make use of <em>Covering Index</em> for query to avoid additional query after searching index.</p>
<blockquote>
<p>Note:  If we need to check the title of Chapter 11 of a book, do we need turn to the page where Chapter 11 starts? No, because the table of contents actually includes the title, which serves as a covering index.<br>
Positive example: Index types include <em>primary key index</em>, <em>unique index</em> and <em>common index</em>. <em>Covering index</em> pertains to a query effect. When refer to explain result, <em>using index</em> may appear in extra columns.</p>
</blockquote>
<p>7. <strong>[Recommended]</strong> Use <em>late join</em> or <em>sub-query</em> to optimize scenarios with many pages.</p>
<blockquote>
<p>Note: Instead of bypassing <em>offset</em> rows, MySQL retrieves totally <em>offset+N</em> rows, then drops off offset rows and returns N rows. It is very inefficient when offset is very big. The solution is either limiting the number of pages to be returned, or rewriting SQL statement when page number exceeds a predefined threshold.<br>
Positive example: Firstly locate the required <em>id</em> range quickly, then join:<br>
select a.* from table1 a, (select id from table1 where <em>some_condition</em> LIMIT 100000, 20) b where a.id=b.id;</p>
</blockquote>
<p>8. <strong>[Recommended]</strong> The target of SQL performance optimization is that the result type of <em>EXPLAIN</em> reaches <em>REF</em> level, or <em>RANGE</em> at least, or CONSTS if possible.</p>
<blockquote>
<p>Counter example: Pay attention to the type of <em>INDEX</em> in <em>EXPLAIN</em> result because it is very slow to do a full scan to the database index file, whose performance nearly equals to an all-table scan.<br>
CONSTS: There is at most one matching row, which is read by the optimizer. It is very fast.<br>
REF: The normal index is used.<br>
RANGE: A given range of index are retrieved, which can be used when a key column is compared to a constant by using any of the =, &lt;&gt;, &gt;, &gt;=, &lt;, &lt;=, IS NULL, &lt;=&gt;, BETWEEN, or IN() operators.</p>
</blockquote>
<p>9. <strong>[Recommended]</strong> Put the most discriminative column to the left most when adding a composite index.</p>
<blockquote>
<p>Positive example: For the sub-clause <em>where a=? and b=?</em>, if data of column <em>a</em> is nearly unique, adding index <em>idx_a</em> is enough.<br>
Note: When <em>equal</em> and <em>non-equal</em> check both exist in query conditions, put the column in <em>equal</em> condition first when adding an index. For example, <em>where a&gt;? and b=?</em>, <em>b</em> should be put as the 1st column of the index, even if column <em>a</em> is more discriminative.</p>
</blockquote>
<p>10. <strong>[For Reference]</strong> Avoid listed below misunderstandings when adding index:<br>
  1) It is false that each query needs one index.<br>
  2) It is false that index consumes story space and degrades <em>update</em>, <em>insert</em> operations significantly.<br>
  3) It is false that <em>unique index</em> should all be achieved from application layer by "check and insert".</p>
<h3><a id="user-content-sql-rules" class="anchor" aria-hidden="true" href="#sql-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>SQL Rules</h3>
<p>1. <strong>[Mandatory]</strong> Do not use COUNT(column_name) or COUNT(constant_value) in place of COUNT(*). COUNT(*) is <em>SQL92</em> defined standard syntax to count the number of rows. It is not database specific and has nothing to do with <em>NULL</em> and <em>non-NULL</em>.</p>
<blockquote>
<p>Note: COUNT(*) counts NULL row in, while  COUNT(column_name) does not take <em>NULL</em> valued row into consideration.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> COUNT(distinct column) calculates number of rows with distinct values in this column, excluding <em>NULL</em> values. Please note that  COUNT(distinct column1, column2) returns <em>0</em> if all values of one of the columns are <em>NULL</em>, even if the other column contains distinct <em>non-NULL</em> values.</p>
<p>3. <strong>[Mandatory]</strong> When all values of one column are <em>NULL</em>, COUNT(column) returns <em>0</em>, while SUM(column) returns <em>NULL</em>, so pay attention to <code>NullPointerException</code> issue when using SUM().</p>
<blockquote>
<p>Positive example: NPE issue could be avoided in this way:<br>
<em>SELECT IF(ISNULL(SUM(g)), 0, SUM(g)) FROM table;</em></p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> Use <em>ISNULL()</em> to check <em>NULL</em> values. Result will be <em>NULL</em> when comparing <em>NULL</em> with any other values.</p>
<blockquote>
<p>Note: <br>
  1) <em>NULL&lt;&gt;NULL</em> returns <em>NULL</em>, rather than <em>false</em>.<br>
  2) <em>NULL=NULL</em> returns <em>NULL</em>, rather than <em>true</em>.<br>
  3) <em>NULL&lt;&gt;1</em> returns <em>NULL</em>, rather than <em>true</em>.</p>
</blockquote>
<p>5. <strong>[Mandatory]</strong> When coding on DB query with paging logic, it should return immediately once count is <em>0</em>, to avoid executing paging query statement followed.</p>
<p>6. <strong>[Mandatory]</strong> <em>Foreign key</em> and <em>cascade update</em> are not allowed. All foreign key related logic should be handled in application layer.</p>
<blockquote>
<p>Note:  e.g. Student table has <em>student_id</em> as primary key, score table has <em>student_id</em> as foreign key. When <em>student.student_id</em> is updated, <em>score.student_id update</em> is also triggered, this is called a <em>cascading update</em>. <em>Foreign key</em> and <em>cascading update</em> are suitable for single machine, low parallel systems, not for distributed, high parallel cluster systems. <em>Cascading updates</em> are strong blocked, as it may lead to a DB update storm. <em>Foreign key</em> affects DB insertion efficiency.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> Stored procedures are not allowed. They are difficult to debug, extend and not portable.</p>
<p>8. <strong>[Mandatory]</strong> When correcting data, delete and update DB records, <em>SELECT</em> should be done first to ensure data correctness.</p>
<p>9. <strong>[Recommended]</strong> <em>IN</em> clause should be avoided. Record set size of the <em>IN</em> clause should be evaluated carefully and control it within 1000, if it cannot be avoided.</p>
<p>10. <strong>[For Reference]</strong> For globalization needs, characters should be represented and stored with <em>UTF-8</em>, and be cautious of character number counting.</p>
<blockquote>
<p>Note: 
SELECT LENGTH("轻松工作"); returns <em>12</em>.<br>
SELECT CHARACTER_LENGTH("轻松工作"); returns <em>4</em>.<br>
Use <em>UTF8MB4</em> encoding to store emoji if needed, taking into account of its difference from <em>UTF-8</em>.</p>
</blockquote>
<p>11. <strong>[For Reference]</strong> <em>TRUNCATE</em> is not recommended when coding, even if it is faster than <em>DELETE</em> and uses less system, transaction log resource. Because <em>TRUNCATE</em> does not have transaction nor trigger DB <em>trigger</em>, problems might occur.</p>
<blockquote>
<p>Note: In terms of Functionality, <em>TRUNCATE TABLE</em> is similar to <em>DELETE</em> without <em>WHERE</em> sub-clause.</p>
</blockquote>
<h3><a id="user-content-orm-rules" class="anchor" aria-hidden="true" href="#orm-rules"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>ORM Rules</h3>
<p>1. <strong>[Mandatory]</strong> Specific column names should be specified during query, rather than using *.</p>
<blockquote>
<p>Note: </p>
</blockquote>
<ol>
<li>* increases parsing cost.</li>
<li>It may introduce mismatch with <em>resultMap</em> when adding or removing query columns.</li>
</ol>
<p>2. <strong>[Mandatory]</strong> Name of <em>Boolean</em> property of <em>POJO</em> classes cannot be prefixed with <em>is</em>, while DB column name should prefix with <em>is</em>. A mapping between properties and columns is required.</p>
<blockquote>
<p>Note: Refer to rules of <em>POJO</em> class and DB column definition, mapping is needed in <em>resultMap</em>. Code generated by <em>MyBatis Generator</em> might need to be adjusted.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Do not use <em>resultClass</em> as return parameters, even if all class property names are the same as DB columns, corresponding DO definition is needed.</p>
<blockquote>
<p>Note: Mapping configuration is needed, to decouple DO definition and table columns, which in turn facilitates maintenance.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> Be cautious with parameters in xml configuration. Do not use <code>${}</code> in place of <code>#{}</code>, <code>#param#</code>. SQL injection may happen in this way.</p>
<p>5. <strong>[Mandatory]</strong> <em>iBatis</em> built in <em>queryForList(String statementName, int start, int size)</em> is not recommended.</p>
<blockquote>
<p>Note: It may lead to <em>OOM</em> issue because its implementation is to retrieve all DB records of statementName's corresponding SQL statement, then start, size subset is applied through subList.<br>
Positive example: Use <em>#start#</em>, <em>#size#</em> in <em>sqlmap.xml</em>.</p>
</blockquote>
<div class="highlight highlight-source-java"><pre><span class="pl-k">Map&lt;<span class="pl-smi">String</span>, <span class="pl-smi">Object</span>&gt;</span> map <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-k">HashMap&lt;<span class="pl-smi">String</span>, <span class="pl-smi">Object</span>&gt;</span>();  
map<span class="pl-k">.</span>put(<span class="pl-s"><span class="pl-pds">"</span>start<span class="pl-pds">"</span></span>, start);  
map<span class="pl-k">.</span>put(<span class="pl-s"><span class="pl-pds">"</span>size<span class="pl-pds">"</span></span>, size);  </pre></div>
<p>6. <strong>[Mandatory]</strong> Do not use <em>HashMap</em> or <em>HashTable</em> as DB query result type.</p>
<p>7. <strong>[Mandatory]</strong> <em>gmt_modified</em> column should be updated with current timestamp simultaneously with DB record update.</p>
<p>8. <strong>[Recommended]</strong> Do not define a universal table updating interface, which accepts POJO as input parameter, and always update table set <em>c1=value1, c2=value2, c3=value3, ...</em> regardless of intended columns to be updated. It is better not to update unrelated columns, because it is error prone, not efficient, and increases <em>binlog</em> storage.</p>
<p>9. <strong>[For Reference]</strong> Do not overuse <em>@Transactional</em>. Because transaction affects QPS of DB, and relevant rollbacks may need be considered, including cache rollback, search engine rollback, message making up, statistics adjustment, etc.</p>
<p>10. <strong>[For Reference]</strong> <em>compareValue</em> of <em>&lt;isEqual&gt;</em> is a constant (normally a number) which is used to compared with property value. <em>&lt;isNotEmpty&gt;</em> means executing corresponding logic when property is not empty and not null. <em>&lt;isNotNull&gt;</em> means executing related logic when property is not null.</p>
<h2><a id="user-content-4-project-specification" class="anchor" aria-hidden="true" href="#4-project-specification"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4. Project Specification</h2>
<h3><a id="user-content-application-layers" class="anchor" aria-hidden="true" href="#application-layers"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Application Layers</h3>
<p>1. <strong>[Recommended]</strong> The upper layer depends on the lower layer by default. Arrow means direct dependent. For example: Open Interface can depend on Web Layer, it can also directly depend on Service Layer, etc.:</p>
<p><a target="_blank" href="/alibaba/Alibaba-Java-Coding-Guidelines/blob/master/layers.png"><img src="/alibaba/Alibaba-Java-Coding-Guidelines/raw/master/layers.png" alt="" style="max-width:100%;"></a></p>
<ul>
<li><strong>Open Interface:</strong> In this layer service is encapsulate to be exposed as RPC interface, or HTTP interface through Web Layer; The layer also implements gateway security control, flow control, etc.</li>
<li><strong>View:</strong> In this layer templates of each terminal render and execute. Rendering approaches include velocity rendering, JS rendering, JSP rendering, and mobile display, etc.</li>
<li><strong>Web Layer:</strong> This layer is mainly used to implement forward access control, basic parameter verification, or  non-reusable services.</li>
<li><strong>Service Layer:</strong> In this layer concrete business logic is implemented.</li>
<li><strong>Manager Layer:</strong> This layer is the common business process layer, which contains the following features:<br>
  1) Encapsulates third-party service, to preprocess return values and exceptions;<br>
  2) The precipitation of general ability of Service Layer, such as caching solutions, middleware general processing;<br>
  3) Interacts with the <em>DAO layer</em>, including composition and reuse of multiple <em>DAO</em> classes.</li>
<li><strong>DAO Layer</strong>: Data access layer, data interacting with MySQL, Oracle and HBase.</li>
<li><strong>External interface or third-party platform:</strong> This layer includes RPC open interface from other departments or companies.</li>
</ul>
<p>2. <strong>[For Reference]</strong> Many exceptions in the <em>DAO Layer</em> cannot be caught by using a fine-grained exception class. The recommended way is to use <code>catch (Exception e)</code>, and <code>throw new DAOException(e)</code>. In these cases, there is no need to print the log because the log should have been caught and printed in <em>Manager Layer/Service Layer</em>.<br>
   Logs about exception in <em>Service Layer</em> must be recorded with as much information about the parameters as possible to make debugging simpler.<br>
   If <em>Manager Layer</em> and <em>Service Layer</em> are deployed in the same server, log logic should be consistent with <em>DAO Layer</em>. If they are deployed separately, log logic should be consistent with each other.<br>
   In <em>Web Layer</em> Exceptions cannot be thrown, because it is already on the top layer and there is no way to deal with abnormal situations. If the exception is likely to cause failure when rendering the page, the page should be redirected to a friendly error page with the friendly error information.<br>
   In <em>Open Interface</em> exceptions should be handled by using <em>error code</em> and <em>error message</em>.</p>
<p>3. <strong>[For Reference]</strong> Layers of Domain Model:</p>
<ul>
<li><strong>DO (Data Object):</strong> Corresponding to the database table structure, the data source object is transferred upward through <em>DAO</em> Layer.</li>
<li><strong>DTO (Data Transfer Object):</strong> Objects which are transferred upward by <em>Service Layer</em> and Manager Layer.</li>
<li><strong>BO (Business Object):</strong> Objects that encapsulate business logic, which can be outputted by <em>Service Layer</em>.</li>
<li><strong>Query</strong>: Data query objects that carry query request from upper layers. Note: Prohibit the use of <code>Map</code> if there are more than 2 query conditions.</li>
<li><strong>VO (View Object):</strong> Objects that are used in <em>Display Layer</em>, which is normally transferred from <em>Web Layer</em>.</li>
</ul>
<h3><a id="user-content-library-specification" class="anchor" aria-hidden="true" href="#library-specification"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Library Specification</h3>
<p>1. <strong>[Mandatory]</strong> Rules of defining GAV:<br>
  1) **G**roupID: <code>com.{company/BU}.{business line}.{sub business line}</code>, at most 4 levels</p>
<blockquote>
<p>Note: {company/BU} for example: such business unit level as Alibaba, Taobao, Tmall, Aliexpress and so on; sub-business line is optional.<br>
Positive example: com.taobao.tddl   com.alibaba.sourcing.multilang</p>
</blockquote>
<p>  2) **A**rtifactID: Product name - module name.</p>
<blockquote>
<p>Positive example: <code>tc-client</code> / <code>uic-api</code> / <code>tair-tool</code></p>
</blockquote>
<p>  3) **V**ersion: Please refer to below</p>
<p>2. <strong>[Mandatory]</strong> Library naming convention: <code>prime version number</code>.<code>secondary version number</code>.<code>revision number</code><br>
  1) <strong>prime version number</strong>: Need to change when there are incompatible API modification, or new features that can change the  product direction.<br>
  2) <strong>secondary version number</strong>: Changed for backward compatible modification.<br>
  3) <strong>revision number</strong>: Changed for fixing bugs or adding features that do not modify the method signature and maintain API compatibility.</p>
<blockquote>
<p>Note: The initial version must be 1.0.0, rather than 0.0.1.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> Online applications should not depend on <em>SNAPSHOT</em> versions (except for security packages); Official releases must be verified from central repository, to make sure that the RELEASE version number has continuity. Version numbers are not allowed to be overridden.</p>
<blockquote>
<p>Note: Avoid using <em>SNAPSHOT</em> is to ensure the idempotent of application release. In addition, it can speed up the code compilation when packaging. If the current version is <em>1.3.3</em>, then the number for the next version can be <em>1.3.4</em>, <em>1.4.0</em> or <em>2.0.0</em>.</p>
</blockquote>
<p>4. <strong>[Mandatory]</strong> When adding or upgrading libraries, remain the versions of dependent libraries unchanged if not necessary. If there is a change, it must be correctly assessed and checked. It is recommended to use command <em>dependency:resolve</em> to compare the information before and after. If the result is identical, find out the differences with the command <em>dependency:tree</em> and use <em>&lt;excludes&gt;</em> to eliminate unnecessary libraries.</p>
<p>5. <strong>[Mandatory]</strong> Enumeration types can be defined or used for parameter types in libraries, but cannot be used for interface return types (POJO that contains enumeration types is also not allowed).</p>
<p>6. <strong>[Mandatory]</strong> When a group of libraries are used, a uniform version variable need to be defined to avoid the inconsistency of version numbers.</p>
<blockquote>
<p>Note: When using <code>springframework-core</code>, <code>springframework-context</code>, <code>springframework-beans</code> with the same version, a uniform version variable ${spring.version} is recommended to be used.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> For the same <em>GroupId</em> and <em>ArtifactId</em>, <em>Version</em> must be the same in sub-projects.</p>
<blockquote>
<p>Note: During local debugging, version number specified in sub-project is used. But when merged into a war, only one version number is applied in the lib directory. Therefore, such case might occur that offline debugging is correct, but failure occurs after online launch.</p>
</blockquote>
<p>8. <strong>[Recommended]</strong> The declaration of dependencies in all <em>POM</em> files should be placed in <em>&lt;dependencies&gt;</em> block. Versions of dependencies should be specified in <em>&lt;dependencyManagement&gt;</em> block.</p>
<blockquote>
<p>Note: In <em>&lt;dependencyManagement&gt;</em> versions of dependencies are specified, but dependencies are not imported. Therefore, in sub-projects dependencies need to be declared explicitly, version and scope of which are read from the parent <em>POM</em>. All declarations in <em>&lt;dependencies&gt;</em> in the main <em>POM</em> will be automatically imported and inherited by all subprojects by default.</p>
</blockquote>
<p>9. <strong>[Recommended]</strong> It is recommended that libraries do not include configuration, at least do not increase the configuration items.</p>
<p>10. <strong>[For Reference]</strong> In order to avoid the dependency conflict of libraries, the publishers should follow the principles below:<br>
  1) <strong>Simple and controllable:</strong>  Remove all unnecessary API and dependencies, only contain Service API, necessary domain model objects, Utils classes, constants, enumerations, etc. If other libraries must be included, better to make the scope as <em>provided</em> and let users to depend on the specific version number. Do not depend on specific log implementation, only depend on the log framework instead.<br>
  2) <strong>Stable and traceable:</strong> Change log of each version should be recorded. Make it easy to check the library owner and where the source code is. Libraries packaged in the application should not be changed unless the user updates the version proactively.</p>
<h3><a id="user-content-server-specification" class="anchor" aria-hidden="true" href="#server-specification"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Server Specification</h3>
<p>1. <strong>[Recommended]</strong> It is recommended to reduce the <em>time_wait</em> value of the <em>TCP</em> protocol for high concurrency servers.</p>
<blockquote>
<p>Note:  By default the operating system will close connection in <em>time_wait</em> state after 240 seconds. In high concurrent situation, the server may not be able to establish new connections because there are too many connections in <em>time_wait</em> state, so the value of <em>time_wait</em> needs to be reduced.<br>
Positive example: Modify the default value (Sec) by modifying the <em>_etcsysctl.conf</em> file on Linux servers:
<code>net.ipv4.tcp\_fin\_timeout = 30</code></p>
</blockquote>
<p>2. <strong>[Recommended]</strong> Increase the maximum number of <em>File Descriptors</em> supported by the server.</p>
<blockquote>
<p>Note: Most operating systems are designed to manage <em>TCP/UDP</em> connections as a file, i.e. one connection corresponds to one <em>File Descriptor</em>. The maximum number of <em>File Descriptors</em> supported by the most Linux servers is 1024. It is easy to make an "open too many files" error because of the lack of <em>File Descriptor</em> when the number of concurrent connections is large, which would cause that new connections cannot be established.</p>
</blockquote>
<p>3. <strong>[Recommended]</strong> Set <code>-XX:+HeapDumpOnOutOfMemoryError</code> parameter for <em>JVM</em>, so <em>JVM</em> will output dump information when <em>OOM</em> occurs.</p>
<blockquote>
<p>Note: <em>OOM</em> does not occur very often, only once in a few months. The dump information printed when error occurs is very valuable for error checking.</p>
</blockquote>
<p>4. <strong>[For Reference]</strong> Use <em>forward</em> for internal redirection and URL assembly tools for external redirection. Otherwise there will be problems about URL maintaining inconsistency and potential security risks.</p>
<h2><a id="user-content-5-security-specification" class="anchor" aria-hidden="true" href="#5-security-specification"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>5. Security Specification</h2>
<p>1. <strong>[Mandatory]</strong> User-owned pages or functions must be authorized.</p>
<blockquote>
<p>Note: Prevent the access and manipulation of other people's data without authorization check, e.g. view or modify other people's orders.</p>
</blockquote>
<p>2. <strong>[Mandatory]</strong> Direct display of user sensitive data is not allowed. Displayed data must be desensitized.</p>
<blockquote>
<p>Note: Personal phone number should be displayed as: 158****9119. The middle 4 digits are hidden to prevent privacy leaks.</p>
</blockquote>
<p>3. <strong>[Mandatory]</strong> <em>SQL</em> parameter entered by users should be checked carefully or limited by <em>METADATA</em>, to prevent <em>SQL</em> injection. Database access by string concatenation <em>SQL</em> is forbidden.</p>
<p>4. <strong>[Mandatory]</strong> Any parameters input by users must go through validation check.</p>
<blockquote>
<p>Note: Ignoring parameter check may cause:</p>
</blockquote>
<ul>
<li>memory leak because of excessive page size</li>
<li>slow database query because of malicious <em>order by</em></li>
<li>arbitrary redirection</li>
<li><em>SQL</em> injection</li>
<li>deserialize injection</li>
<li><em>ReDoS</em></li>
</ul>
<blockquote>
<p>Note: In Java <em>regular expressions</em> is used to validate client input. Some <em>regular expressions</em> can validate common user input without any problem, but it could lead to a dead cycle if the attacker uses a specially constructed string to verify.</p>
</blockquote>
<p>5. <strong>[Mandatory]</strong> It is forbidden to output user data to <em>HTML</em> page without security filtering or proper escaping.</p>
<p>6. <strong>[Mandatory]</strong> Form and <em>AJAX</em> submission must be filtered by <em>CSRF</em> security check.</p>
<blockquote>
<p>Note: <em>CSRF</em> (Cross-site Request Forgery) is a kind of common programming flaw. For applications/websites with <em>CSRF</em> leaks, attackers can construct <em>URL</em> in advance and modify the user parameters in database as long as the victim user visits without notice.</p>
</blockquote>
<p>7. <strong>[Mandatory]</strong> It is necessary to use the correct anti-replay restrictions, such as number restriction, fatigue control, verification code checking, to avoid abusing of platform resources, such as text messages, e-mail, telephone, order, payment.</p>
<blockquote>
<p>Note: For example, if there is no limitation to the times and frequency when sending verification codes to mobile phones, users might be bothered and <em>SMS</em> platform resources might be wasted.</p>
</blockquote>
<p>8. <strong>[Recommended]</strong> In scenarios when users generate content (e.g., posting, comment, instant messages), anti-scam word filtering and other risk control strategies must be applied.</p>
</article>
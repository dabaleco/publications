<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>00 - to 05</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__left">
    <div class="stackedit__toc">
      
<ul>
<li><a href="#introduction-to-r">Introduction to R</a></li>
<li><a href="#r-101">R 101</a>
<ul>
<li><a href="#the-workspace">The workspace</a></li>
<li><a href="#using-source-functions">Using source functions</a></li>
</ul>
</li>
<li><a href="#operators">Operators</a>
<ul>
<li><a href="#r-logical-operators">R Logical Operators</a></li>
<li><a href="#r-miscellaneous-operators">R Miscellaneous Operators</a></li>
</ul>
</li>
<li><a href="#reading-and-writing-data">Reading and writing data1</a>
<ul>
<li><a href="#reading-data">Reading data</a></li>
</ul>
</li>
<li><a href="#data-types">Data types</a>
<ul>
<li><a href="#vectors-matrices-dataframes-lists-factors--missing-values">Vectors, matrices, dataframes, lists, factors & Missing values</a></li>
<li><a href="#dataframes">Dataframes</a></li>
</ul>
</li>
</ul>

    </div>
  </div>
  <div class="stackedit__right">
    <div class="stackedit__html">
      <h1 id="introduction-to-r">Introduction to R</h1>
<p><img src="https://dupri.duke.edu/sites/default/files/2022-01/R2022_0.jpg" alt=""></p>
<h1 id="r-101">R 101</h1>
<h2 id="the-workspace">The workspace</h2>
<p>The workspace is your current R working environment and includes any user-defined objects (vectors, matrices, data frames, lists, functions). At the end of an R session, the user can save an image of the current workspace that is automatically reloaded the next time R is started. Commands are entered interactively at the R user prompt. <strong>Up</strong> and <strong>down arrow keys</strong> scroll through your command history.</p>
<p>You will probably want to keep different projects in different physical directories. Here are some standard commands for managing your workspace.</p>
<h3 id="useful-commands">Useful commands</h3>
<h4 id="current-directory-and-objects-in-workspace">Current directory and objects in workspace</h4>
<pre class=" language-r"><code class="prism  language-r">getwd<span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token comment"># print the current working directory - cwd</span>
dir<span class="token punctuation">(</span><span class="token punctuation">)</span>    <span class="token comment"># list the objects in the current workspace</span>
setwd<span class="token punctuation">(</span>mydirectory<span class="token punctuation">)</span>      <span class="token comment"># change to mydirectory</span>
setwd<span class="token punctuation">(</span><span class="token string">"c:/docs/mydir"</span><span class="token punctuation">)</span>  <span class="token comment"># note / instead of \ in windows</span>
</code></pre>
<p><a href="https://www.statmethods.net/interface/workspace.html">Reference</a></p>
<h2 id="using-source-functions">Using <code>source</code> functions</h2>
<p>We can create functions, save it into an <code>r</code> file, and use it in another script.</p>
<p>For doing that, we must save the file, with an <code>.r</code> extension, and use the command <code>source("path/to/.r/file")</code></p>
<p><strong>Function to save in <code>myFunction.r</code></strong></p>
<pre class=" language-r"><code class="prism  language-r">myfunction <span class="token operator">&lt;-</span> <span class="token keyword">function</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">{</span>
x<span class="token operator">&lt;-</span>rnorm<span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span>
mean<span class="token punctuation">(</span>x<span class="token punctuation">)</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Load function and use it in another script</strong></p>
<pre class=" language-r"><code class="prism  language-r">source<span class="token punctuation">(</span><span class="token string">"myFunction.r"</span><span class="token punctuation">)</span>
result <span class="token operator">&lt;-</span> myfunction<span class="token punctuation">(</span><span class="token punctuation">)</span>
print<span class="token punctuation">(</span>result<span class="token punctuation">)</span>
<span class="token comment"># [1] 0.1203113</span>
</code></pre>
<h1 id="operators">Operators</h1>
<p><a href="https://www.w3schools.com/r/r_operators.asp">W3 Reference</a><br>
<a href="https://www.datacamp.com/tutorial/operators-in-r">Datacamp</a></p>
<h2 id="r-logical-operators">R Logical Operators</h2>

<table>
<thead>
<tr>
<th>Operator</th>
<th>Symbol</th>
</tr>
</thead>
<tbody>
<tr>
<td>AND</td>
<td>&amp;</td>
</tr>
<tr>
<td>OR</td>
<td>|</td>
</tr>
<tr>
<td>NOT</td>
<td>!</td>
</tr>
</tbody>
</table><p>Logical operators are used to combine conditional statements:</p>

<table>
<thead>
<tr>
<th>Operator</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>&amp;</td>
<td>Element-wise Logical AND operator. It returns TRUE if both elements are TRUE</td>
</tr>
<tr>
<td>&amp;&amp;</td>
<td>Logical AND operator - Returns TRUE if both statements are TRUE</td>
</tr>
<tr>
<td>|</td>
<td>Elementwise- Logical OR operator. It returns TRUE if one of the statement is TRUE</td>
</tr>
<tr>
<td>||</td>
<td>Logical OR operator. It returns TRUE if one of the statement is TRUE.</td>
</tr>
<tr>
<td>!</td>
<td>Logical NOT - returns FALSE if statement is TRUE</td>
</tr>
</tbody>
</table><hr>
<p><em>Examples</em></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># AND</span>
<span class="token boolean">TRUE</span> <span class="token operator">&amp;</span> <span class="token boolean">TRUE</span>
<span class="token comment">#&gt;&gt;&gt; TRUE</span>
<span class="token boolean">TRUE</span> <span class="token operator">&amp;</span> <span class="token boolean">FALSE</span>
<span class="token comment">#&gt;&gt;&gt; FALSE</span>
<span class="token comment"># OR</span>
<span class="token boolean">TRUE</span> <span class="token operator">|</span> <span class="token boolean">TRUE</span>
<span class="token comment">#&gt;&gt;&gt; TRUE</span>
<span class="token boolean">TRUE</span> <span class="token operator">|</span> <span class="token boolean">FALSE</span>
<span class="token comment">#&gt;&gt;&gt; TRUE</span>
<span class="token comment"># NOT</span>
<span class="token operator">!</span><span class="token boolean">TRUE</span>
<span class="token comment">#&gt;&gt;&gt; FALSE</span>
<span class="token operator">!</span><span class="token boolean">FALSE</span>
<span class="token comment">#&gt;&gt;&gt; TRUE</span>
</code></pre>
<hr>
<blockquote>
<p>📝 <strong>“&amp;” vs. “&amp;&amp;”, and “|” vs. "||"</strong><br>
&amp;&amp; (double ampersand) only examinates the first element of a vector</p>
</blockquote>
<pre class=" language-r"><code class="prism  language-r">c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span> <span class="token operator">&amp;</span> c <span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token boolean">TRUE</span> <span class="token boolean">FALSE</span>
c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span> <span class="token operator">&amp;&amp;</span> c <span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token boolean">TRUE</span>
</code></pre>
<blockquote>
<p>|| (double or operator) only examinates the first element of a vector</p>
</blockquote>
<pre class=" language-r"><code class="prism  language-r">c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span> <span class="token operator">|</span> c <span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span><span class="token operator">&gt;</span> TRUETRUE
c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span> <span class="token operator">|</span> c <span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token boolean">TRUE</span><span class="token punctuation">}</span><span class="token punctuation">{</span>
</code></pre>
<hr>
<h2 id="r-miscellaneous-operators">R Miscellaneous Operators</h2>
<p>Miscellaneous operators are used to manipulate data:</p>

<table>
<thead>
<tr>
<th>Operator</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>:</td>
<td>Creates a series of numbers in a sequence</td>
<td>x &lt;- 1:10</td>
</tr>
<tr>
<td>%in%</td>
<td>Find out if an element belongs to a vector</td>
<td>x %in% y</td>
</tr>
<tr>
<td>%*%</td>
<td>Matrix Multiplication</td>
<td>x &lt;- Matrix1 %*% Matrix2</td>
</tr>
</tbody>
</table><h1 id="reading-and-writing-data">Reading and writing data<sup class="footnote-ref"><a href="#fn1" id="fnref1">1</a></sup></h1>
<p>Principal functions for <em>reading</em> data into R</p>
<ul>
<li><code>read.table</code> or <code>read.csv</code> for reading tabular data</li>
<li><code>readLines</code> for reading a text file</li>
<li><code>source</code> &amp; <code>dget</code> for reading in R code files</li>
</ul>
<p>Principal functions for <em>writing</em> data from R to files</p>
<ul>
<li><code>write.table()</code></li>
<li><code>writeLines()</code></li>
<li><code>dump</code></li>
</ul>
<h2 id="reading-data">Reading data</h2>
<h3 id="reading-data-files-with-read.table-or-read.csv">Reading data files with <code>read.table()</code> or read.csv()</h3>
<p><code>read.table()</code> and <code>read.csv()</code>is one of the most commonly used functions for reading tabular data.</p>
<p>The difference between those are that <code>read.table()</code> is used on <code>.txt</code>files, and by default, separator is the space; and <code>read.csv()</code> is intended for <code>.csv</code> files, and the default separator is the comma.</p>
<p><strong>Arguments:</strong></p>
<ul>
<li><em>file</em>: file path and name</li>
<li><em>header</em>: logical (TRUE or FALSE) indicating if file has a header line</li>
<li><em>sep</em>: a “string” indicating how columns are separated</li>
<li><em>colClasses</em>: a vector indicating class of each column in dataset</li>
<li><em>skip</em>: number of lines to skip from beginning</li>
<li><em>stringAsFactors</em>: assess if some character variable must be coded as a factor</li>
</ul>
<h3 id="textual-formats-dumpdput">Textual formats (<code>dump()</code>,<code>dput()</code>)</h3>
<p>Dumping and dputing are different than metadata, and results in textual format that is editable.  The disadvantage is that is not very space-efficient.</p>
<h4 id="working-with-a-single-file-dput-dget">Working with a single file: (<code>dput()</code>, <code>dget()</code>)</h4>
<p>If i’m working with a single file, I can use <code>dput(df, file = "path_to/file.R")</code> to save the file, and <code>dget(file = "path_to/file.R")</code> to load it.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> df <span class="token operator">&lt;-</span> data.frame<span class="token punctuation">(</span>x <span class="token operator">=</span> <span class="token number">1</span><span class="token operator">:</span><span class="token number">3</span><span class="token punctuation">,</span> y <span class="token operator">=</span> round<span class="token punctuation">(</span>rnorm<span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> dput<span class="token punctuation">(</span>df<span class="token punctuation">,</span> file <span class="token operator">=</span> <span class="token string">"dputExample.R"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> new_df <span class="token operator">=</span> dget<span class="token punctuation">(</span>file <span class="token operator">=</span> <span class="token string">"dputExample.R"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> df <span class="token operator">==</span> new_df
        x    y
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span> <span class="token boolean">TRUE</span> <span class="token boolean">TRUE</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span> <span class="token boolean">TRUE</span> <span class="token boolean">TRUE</span>
<span class="token punctuation">[</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token punctuation">]</span> <span class="token boolean">TRUE</span> <span class="token boolean">TRUE</span>
</code></pre>
<h4 id="working-with-a-multiple-files-dump-source">Working with a multiple files: (<code>dump()</code>, <code>source()</code>)</h4>
<p>Similar to <code>dput()</code>, <code>dget()</code> but working with multiple objects.</p>
<pre class=" language-r"><code class="prism  language-r">object_1 <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">,</span><span class="token number">5</span><span class="token punctuation">)</span>
df <span class="token operator">&lt;-</span> data.frame<span class="token punctuation">(</span>x <span class="token operator">=</span> <span class="token number">1</span><span class="token operator">:</span><span class="token number">3</span><span class="token punctuation">,</span> y <span class="token operator">=</span> round<span class="token punctuation">(</span>rnorm<span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
dump<span class="token punctuation">(</span>c<span class="token punctuation">(</span><span class="token string">"object_1"</span><span class="token punctuation">,</span> <span class="token string">"df"</span><span class="token punctuation">)</span><span class="token punctuation">,</span> file <span class="token operator">=</span> <span class="token string">"dumpExample.R"</span><span class="token punctuation">)</span>
source<span class="token punctuation">(</span>file <span class="token operator">=</span> <span class="token string">"dumpExample.R"</span><span class="token punctuation">)</span>
</code></pre>
<h3 id="connections-interfaces">Connections interfaces</h3>
<p>Connections can be made to most common files.</p>
<ul>
<li><code>file()</code> opens a connection to a file</li>
<li><code>gzfile()</code> opens a connection to a file compressed with gzip</li>
<li><code>bzfile()</code> opens a connection to a file compressed with bzip2</li>
<li><code>url()</code> opens a connection to a web page</li>
</ul>
<pre class=" language-r"><code class="prism  language-r"><span class="token keyword">function</span><span class="token punctuation">(</span>description <span class="token operator">=</span> <span class="token string">""</span><span class="token punctuation">,</span> 
		 open <span class="token operator">=</span> <span class="token string">"r"</span> <span class="token comment"># or "w", or "a", </span>
		 blocking <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> 
		 encoding <span class="token operator">=</span> getOption<span class="token punctuation">(</span><span class="token string">"encoding"</span><span class="token punctuation">)</span>
		 <span class="token punctuation">)</span>
</code></pre>
<ul>
<li>description is the name of the file</li>
<li>open is a code indicating
<ul>
<li>“r” read only</li>
<li>“w” writing (and initializing a new file</li>
<li>“a” appending</li>
<li>“rb”, “wb”, “ab”, reading, writing and appending in binary mode</li>
</ul>
</li>
</ul>
<h4 id="reading-lines-of-a-text-file">Reading lines of a text file</h4>
<p>After opening the connection, we can use <code>readLines(connection, n = int)</code> function.</p>
<pre class=" language-r"><code class="prism  language-r">connection <span class="token operator">&lt;-</span> file<span class="token punctuation">(</span><span class="token string">'name of file.txt'</span><span class="token punctuation">,</span>
            open <span class="token operator">=</span> <span class="token string">'r'</span><span class="token punctuation">)</span>
readLines<span class="token punctuation">(</span>con<span class="token punctuation">,</span> n <span class="token operator">=</span> <span class="token number">100</span><span class="token punctuation">)</span>

</code></pre>
<h4 id="reading-lines-of-a-web-page">Reading lines of a web page</h4>
<p>After opening the connection, we can use <code>readLines(connection, n = int)</code> function.</p>
<pre class=" language-r"><code class="prism  language-r">connection <span class="token operator">&lt;-</span> url<span class="token punctuation">(</span><span class="token string">'http://...'</span><span class="token punctuation">,</span>
            open <span class="token operator">=</span> <span class="token string">'r'</span><span class="token punctuation">)</span>
readLines<span class="token punctuation">(</span>con<span class="token punctuation">,</span> n <span class="token operator">=</span> <span class="token number">100</span><span class="token punctuation">)</span>

</code></pre>
<h4 id="write-lines-in-a-text-file">Write lines in a text file</h4>
<p>After opening the connection (with <code>open = "r"</code>), we can use <code>writeLines(connection, n = int)</code> function.</p>
<h1 id="data-types">Data types</h1>
<h2 id="vectors-matrices-dataframes-lists-factors--missing-values">Vectors, matrices, dataframes, lists, factors &amp; Missing values</h2>
<ul>
<li><strong>Vectors</strong> (one dimensional array): can hold numeric, character or logical values. The elements in a vector all have the same data type.</li>
<li><strong>Matrices</strong> (two dimensional array): can hold numeric, character or logical values. The elements in a matrix all have the same data type.</li>
<li><strong>Data frames</strong> (two-dimensional objects): can hold numeric, character or logical values. Within a column all elements have the same data type, but different columns can be of different data type.</li>
</ul>
<h3 id="variable-assignment">Variable assignment</h3>
<pre class=" language-r"><code class="prism  language-r">my_var <span class="token operator">&lt;-</span> var_value
</code></pre>
<h3 id="objects">Objects</h3>
<p>Everything in <code>R</code> is an object.</p>
<p>R has five basic <em>classes</em> of objects:</p>
<ul>
<li>character</li>
<li>numeric (real numbers)</li>
<li>integer</li>
<li>complex</li>
<li>logical (True/False)</li>
</ul>
<p>We can say that:</p>
<ul>
<li>Decimal values (real numbers) are called <strong>numerics</strong></li>
<li>Whole numbers values  are called <strong>integers</strong> (they are also numerics)</li>
<li>Boolean values <code>TRUE</code> or <code>FALSE</code> are called <strong>logical</strong></li>
<li>Text vaues are called <strong>characters</strong></li>
</ul>
<h4 id="checking-data-types">Checking data types</h4>
<pre class=" language-r"><code class="prism  language-r">class<span class="token punctuation">(</span>variable<span class="token punctuation">)</span>
<span class="token comment">#&gt;"character" or "logical" or "numeric"</span>
</code></pre>
<h4 id="numbers">Numbers</h4>
<p>Numbers are generally treated as numeric objects</p>
<h5 id="integers">Integers</h5>
<p>To explicitly declare an integer, must be used de <code>L</code> suffix.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> x <span class="token operator">&lt;-</span> <span class="token number">1</span>
<span class="token operator">&gt;</span> y <span class="token operator">&lt;-</span> <span class="token number">1L</span>
<span class="token operator">&gt;</span> class<span class="token punctuation">(</span>x<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"numeric"</span>
<span class="token operator">&gt;</span> class<span class="token punctuation">(</span>y<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"integer"</span>
</code></pre>
<h5 id="infinity">Infinity</h5>
<p><code>Inf</code> represents infinity and can be used in ordinary calculations</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> <span class="token number">100</span><span class="token operator">/</span><span class="token number">Inf</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">0</span>
</code></pre>
<h5 id="nan-not-a-number"><code>NaN</code> (Not a number)</h5>
<p><code>NaN</code> represents an undefined value.  Can also be thought as a missing value.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> <span class="token number">0</span><span class="token operator">/</span><span class="token number">0</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">NaN</span>
</code></pre>
<h4 id="attributes">Attributes</h4>
<p>R objects can have attributes</p>
<ul>
<li>names</li>
<li>dimensions</li>
<li>class</li>
<li>length</li>
</ul>
<p>Attributes can be accessed using <code>attributes()</code> function.</p>
<h3 id="data-types-1">Data types</h3>
<h4 id="vectors">Vectors</h4>
<blockquote>
<p><em>Vector</em>:  one dimension arrays that can hold numeric data, character data or logical data.  Is a tool to store data.<br>
A vector can only contain objects of the same class.</p>
</blockquote>
<blockquote>
<p>⚠️ The exception is a list, which is represented as a vector but can contain object of differente classes</p>
</blockquote>
<blockquote>
<p>👀 When different objects are mixed in a vector, <em>coercion occurs</em>, so that every element in vector is of the same class.</p>
</blockquote>
<h5 id="create-vector">Create vector</h5>
<p>To create a vector, you use the tool <code>c()</code></p>
<pre class=" language-r"><code class="prism  language-r">numeric_vector <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span>
character_vector <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"str_1"</span><span class="token punctuation">,</span> <span class="token string">"str_2"</span><span class="token punctuation">,</span> <span class="token string">"int_3"</span><span class="token punctuation">)</span>
</code></pre>
<p>Empty vectors can be created with <code>vector(class, length)</code> function.</p>
<pre class=" language-r"><code class="prism  language-r">vector<span class="token punctuation">(</span><span class="token string">"class"</span><span class="token punctuation">,</span> length <span class="token operator">=</span> int<span class="token punctuation">)</span>
	<span class="token comment"># where class:</span>
		<span class="token comment"># "numeric"</span>
		<span class="token comment"># "character"</span>
		<span class="token comment"># "logical"</span>
		<span class="token comment"># "integer"</span>
		<span class="token comment"># "complex"</span>
	<span class="token comment"># and length is an integer (1, 2, ...)</span>

<span class="token operator">&gt;</span> vector<span class="token punctuation">(</span><span class="token string">"numeric"</span><span class="token punctuation">,</span> length <span class="token operator">=</span> <span class="token number">10</span><span class="token punctuation">)</span>
 <span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span> <span class="token number">0</span>
</code></pre>
<h5 id="give-name-to-the-components-of-a-vector">Give name to the components of a vector</h5>
<p>It can be given a name to each component of the vector using the <code>names()</code> function.</p>
<pre class=" language-r"><code class="prism  language-r">numeric_vector <span class="token operator">&lt;-</span> c <span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">,</span><span class="token number">5</span><span class="token punctuation">)</span>
weekday_names <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"Monday"</span><span class="token punctuation">,</span><span class="token string">"Tuesday"</span><span class="token punctuation">,</span><span class="token string">"Wednesday"</span><span class="token punctuation">,</span><span class="token string">"Thursday"</span><span class="token punctuation">,</span><span class="token string">"Friday"</span><span class="token punctuation">)</span>
names<span class="token punctuation">(</span>numeric_vector<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> weekday_names
</code></pre>
<h5 id="element-wise-sum">Element wise sum</h5>
<pre class=" language-r"><code class="prism  language-r">c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span> <span class="token operator">+</span> c<span class="token punctuation">(</span><span class="token number">4</span><span class="token punctuation">,</span> <span class="token number">5</span><span class="token punctuation">,</span> <span class="token number">6</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token number">5</span> <span class="token number">7</span> <span class="token number">9</span>
</code></pre>
<h5 id="sum-of-components-of-a-vector">Sum of components of a vector</h5>
<pre class=" language-r"><code class="prism  language-r">vec <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span>
sum<span class="token punctuation">(</span>vec<span class="token punctuation">)</span>
<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token number">6</span>
</code></pre>
<h5 id="change-the-class-elements-of-a-vector">Change the class elements of a vector</h5>
<p>Objects can be explicitly coerced from one class to another using the <code>as.*</code> functions.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> x <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> class<span class="token punctuation">(</span>x<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"numeric"</span>
<span class="token operator">&gt;</span> x <span class="token operator">=</span> as.character<span class="token punctuation">(</span>x<span class="token punctuation">)</span>
<span class="token operator">&gt;</span> class<span class="token punctuation">(</span>x<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"character"</span>
</code></pre>
<p>The functions are:</p>
<ul>
<li><code>as.numeric()</code></li>
<li><code>as.character()</code></li>
<li><code>as.logical()</code></li>
</ul>
<h4 id="lists">Lists</h4>
<blockquote>
<p><em>Lists</em>: A <em>list</em> is a special type of vector that can contain elements of different classes.</p>
</blockquote>
<p>A list in R allows you to gather a variety of objects under one name (that is, the name of the list) in an ordered way. These objects can be matrices, vectors, data frames, even other lists, etc. It is not even required that these objects are related to each other in any way.</p>
<h5 id="create-lists-list">Create lists: <code>list()</code></h5>
<p>To construct a list you use the function <a href="http://www.rdocumentation.org/packages/base/functions/list"><code>list()</code></a>:</p>
<h6 id="unnamed-list">Unnamed list</h6>
<pre class=" language-r"><code class="prism  language-r">my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>comp1<span class="token punctuation">,</span> comp2 <span class="token ellipsis">...</span><span class="token punctuation">)</span>
</code></pre>
<p><em>for example:</em></p>
<pre class=" language-r"><code class="prism  language-r">myList <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token string">"a"</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span>
</code></pre>
<h6 id="named-list">Named list</h6>
<p><strong>Naming components when created</strong></p>
<pre class=" language-r"><code class="prism  language-r">my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>name1 <span class="token operator">=</span> comp1<span class="token punctuation">,</span> name2 <span class="token operator">=</span> comp2 <span class="token ellipsis">...</span><span class="token punctuation">)</span>
</code></pre>
<p><em>For example:</em></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> myList <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>monday <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> tuesday <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">,</span> wednesday <span class="token operator">=</span> <span class="token number">3</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> myList
<span class="token operator">$</span>monday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>

<span class="token operator">$</span>tuesday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">2</span>

<span class="token operator">$</span>wednesday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span>
</code></pre>
<p><strong>Using <code>names()</code> function</strong><br>
As vectors, we can name the components of a list using <code>names()</code> function.</p>
<pre class=" language-r"><code class="prism  language-r">my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>your_comp1<span class="token punctuation">,</span> your_comp2<span class="token punctuation">)</span>
names<span class="token punctuation">(</span>my_list<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"name1"</span><span class="token punctuation">,</span> <span class="token string">"name2"</span><span class="token punctuation">)</span>
</code></pre>
<p><em>For example:</em></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> numeric_list <span class="token operator">&lt;-</span> list <span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">,</span><span class="token number">5</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> weekday_names <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"Monday"</span><span class="token punctuation">,</span><span class="token string">"Tuesday"</span><span class="token punctuation">,</span><span class="token string">"Wednesday"</span><span class="token punctuation">,</span><span class="token string">"Thursday"</span><span class="token punctuation">,</span><span class="token string">"Friday"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> names<span class="token punctuation">(</span>numeric_list<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> weekday_names
<span class="token operator">&gt;</span> numeric_list
<span class="token operator">$</span>Monday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>

<span class="token operator">$</span>Tuesday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">2</span>

<span class="token operator">$</span>Wednesday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span>

<span class="token operator">$</span>Thursday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">4</span>

<span class="token operator">$</span>Friday
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">5</span>
</code></pre>
<h5 id="selecting-subsetting-elements-from-a-list">Selecting (subsetting) elements from a list</h5>
<h6 id="subsetting-by-position">1. Subsetting by position</h6>
<p>One way to select a component of the list is using the numbered position of that component, using <code>[]</code></p>
<pre class=" language-r"><code class="prism  language-r">my_list<span class="token punctuation">[</span>int<span class="token punctuation">]</span>  <span class="token comment">#where int is the "place" of the component to select</span>
</code></pre>
<p><em>For example:</em></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>a <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> b <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span> c <span class="token operator">=</span> <span class="token string">"text"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token comment"># Extracts the first element as a list</span>
<span class="token operator">$</span>a
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span>c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">]</span> <span class="token comment"># Extracts the first and third elements as a list</span>
<span class="token operator">$</span>a
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>
<span class="token operator">$</span>c
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"text"</span>
</code></pre>
<p>Double brackets  <code>[[ ]]</code>: Extracts a single element from a list, simplifying the output to the element’s original data type.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>a <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> b <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span> c <span class="token operator">=</span> <span class="token string">"text"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">]</span> <span class="token comment"># Extracts the first element (value 1)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">]</span><span class="token punctuation">]</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token comment"># Accesses the first element within the second list element</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">2</span>
</code></pre>
<h6 id="subsetting-by-name">2. Subsetting by name</h6>
<p>Another way is to refer to the name of the components, using <code>[[]]</code> or <code>$</code> sign. <sup class="footnote-ref"><a href="#fn1" id="fnref1:1">1</a></sup></p>
<pre class=" language-r"><code class="prism  language-r">my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token string">"my_component"</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
my_list<span class="token operator">$</span>my_component
</code></pre>
<p>To select a component of list, included in another list, simply concatenate selections:</p>
<pre class=" language-r"><code class="prism  language-r">my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">]</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span>
my_list<span class="token operator">$</span>my_component<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span>
</code></pre>
<h6 id="subsetting-with-logical-vectors">3. Subsetting with logical vectors</h6>
<p>You can use a logical vector of the same length as the list to select elements where the corresponding logical value is  <code>TRUE</code>.</p>
<pre class=" language-r"><code class="prism  language-r">    my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>a <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> b <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span> c <span class="token operator">=</span> <span class="token string">"text"</span><span class="token punctuation">)</span>
    my_list<span class="token punctuation">[</span>c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span><span class="token punctuation">]</span> <span class="token comment"># Extracts the first and third elements</span>
</code></pre>
<h6 id="subsetting-nested-element">4. Subsetting nested element</h6>
<p>To get elements of a list inside a list (nested elements), there are two ways</p>
<ul>
<li>A vector inside two brackets, were the first element of the vector is the index of were is the list inside a list, and the second element is the index of the element inside the list inside the list :<br>
<code>my_list[[c(index of list inside the list, index of element of the list inside the list)]]</code></li>
<li>The index of the list inside the list between double brackets, and then the index of the element of the list inside the list between double brackets:<br>
<code>my_list[[index of list inside the list]][[index of the element of the list inside the list between double brackets]]</code></li>
</ul>
<pre class=" language-r"><code class="prism  language-r">my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>a <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> b <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span> c <span class="token operator">=</span> <span class="token string">"text"</span><span class="token punctuation">)</span> 
my_list<span class="token punctuation">[</span><span class="token punctuation">[</span>c<span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">)</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">]</span><span class="token punctuation">]</span><span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
</code></pre>
<h5 id="inspecting-lists">Inspecting lists</h5>
<p>When lists are inspected, elements will have double brackets around them (vectors only have single brackets).</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> myList <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token string">"a"</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> myList
<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>

<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"a"</span>

<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token number">3</span><span class="token punctuation">]</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token boolean">TRUE</span>
</code></pre>
<h4 id="matrices">Matrices</h4>
<p>A matrix is a collection of elements of the same data type (numeric, character, or logical) arranged into a fixed number of rows and columns. Since you are only working with rows and columns, a matrix is called two-dimensional.</p>
<p>So, matrices has a <em>dimension</em> attribute</p>
<h5 id="define-a-matrix">Define a matrix</h5>
<p>You can construct a matrix in R with the <code>matrix()</code>function. Consider the following example:</p>
<pre class=" language-r"><code class="prism  language-r">my_matrix <span class="token operator">=</span> matrix<span class="token punctuation">(</span>data<span class="token punctuation">,</span> 
	byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token comment"># allows to fill the matrix by row </span>
	nrow <span class="token operator">=</span> int<span class="token punctuation">,</span> 
	ncol <span class="token operator">=</span> int<span class="token punctuation">)</span>

<span class="token comment"># Example</span>
<span class="token operator">&gt;</span> my_matrix <span class="token operator">&lt;-</span> matrix<span class="token punctuation">(</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">6</span><span class="token punctuation">,</span> byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> nrow <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">,</span> ncol <span class="token operator">=</span> <span class="token number">3</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_matrix
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">1</span>    <span class="token number">2</span>    <span class="token number">3</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">4</span>    <span class="token number">5</span>    <span class="token number">6</span>
<span class="token operator">&gt;</span> dim<span class="token punctuation">(</span>my_matrix<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">2</span> <span class="token number">3</span>
<span class="token operator">&gt;</span> attributes<span class="token punctuation">(</span>my_matrix<span class="token punctuation">)</span>
<span class="token operator">$</span>dim
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">2</span> <span class="token number">3</span>
</code></pre>
<h5 id="give-name-to-a-matrix-columns-and-rows">Give name to a matrix columns and rows</h5>
<p>Similar to vectors, you can add names for the rows and the columns of a matrix, using <code>rownames()</code> &amp; <code>colnames()</code> functions.</p>
<pre class=" language-r"><code class="prism  language-r">rownames<span class="token punctuation">(</span>my_matrix<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> row_names_vector
colnames<span class="token punctuation">(</span>my_matrix<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> col_names_vector
</code></pre>
<h5 id="calculates-sum-for-each-row-or-column">Calculates sum for each row or column</h5>
<p>The function <code>rowSums()</code> conveniently calculates the totals for each row of a matrix.<br>
The function <code>colSums()</code> calculates the totals for each column of a matrix.</p>
<pre class=" language-r"><code class="prism  language-r">rowSums<span class="token punctuation">(</span>my_matrix<span class="token punctuation">)</span>
</code></pre>
<h5 id="add-columns-or-rows-to-a-matrix">Add columns (or rows) to a matrix</h5>
<p>You can add a column or multiple columns to a matrix with the <code>cbind()</code> function, which merges matrices and/or vectors together by column.<br>
For rows, it can be used <code>rbind()</code> function</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_matrix <span class="token operator">&lt;-</span> matrix<span class="token punctuation">(</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">6</span><span class="token punctuation">,</span> byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> nrow <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">,</span> ncol <span class="token operator">=</span> <span class="token number">3</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_second_matrix <span class="token operator">&lt;-</span> matrix<span class="token punctuation">(</span><span class="token number">7</span><span class="token operator">:</span><span class="token number">10</span><span class="token punctuation">,</span> byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> nrow <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">,</span> ncol <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_third_matrix <span class="token operator">&lt;-</span> matrix<span class="token punctuation">(</span><span class="token number">11</span><span class="token operator">:</span><span class="token number">13</span><span class="token punctuation">,</span> byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> nrow <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">,</span> ncol <span class="token operator">=</span> <span class="token number">3</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_combined_matrix_bycol <span class="token operator">&lt;-</span> cbind<span class="token punctuation">(</span>my_matrix<span class="token punctuation">,</span> my_second_matrix<span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_combined_matrix_bycol
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">5</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">1</span>    <span class="token number">2</span>    <span class="token number">3</span>    <span class="token number">7</span>    <span class="token number">8</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">4</span>    <span class="token number">5</span>    <span class="token number">6</span>    <span class="token number">9</span>   <span class="token number">10</span>
<span class="token operator">&gt;</span> my_combined_matrix_byrow <span class="token operator">&lt;-</span> rbind<span class="token punctuation">(</span>my_matrix<span class="token punctuation">,</span> my_third_matrix<span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_combined_matrix_byrow
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">1</span>    <span class="token number">2</span>    <span class="token number">3</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">4</span>    <span class="token number">5</span>    <span class="token number">6</span>
<span class="token punctuation">[</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token punctuation">]</span>   <span class="token number">11</span>   <span class="token number">12</span>   <span class="token number">13</span>
</code></pre>
<h5 id="selection-of-matrix-elements">Selection of matrix elements</h5>
<p>Similar to vectors, you can use the square brackets [ ] to select one or multiple elements from a matrix. Whereas vectors have one dimension, matrices have two dimensions. You should therefore use a comma to separate the rows you want to select from the columns.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_matrix <span class="token operator">&lt;-</span> matrix<span class="token punctuation">(</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">6</span><span class="token punctuation">,</span> nrow <span class="token operator">=</span> <span class="token number">2</span><span class="token punctuation">,</span> ncol<span class="token operator">=</span><span class="token number">3</span><span class="token punctuation">,</span> byrow <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_matrix<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token comment"># subsetting the first row and first column element</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span>
<span class="token operator">&gt;</span> my_matrix<span class="token punctuation">[</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">2</span><span class="token punctuation">]</span> <span class="token comment"># subsetting the first two rows and first two columns</span>
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">1</span>    <span class="token number">3</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">2</span>    <span class="token number">4</span>
<span class="token operator">&gt;</span> my_matrix<span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">]</span> <span class="token comment"># subsetting all rows of the second column</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span> <span class="token number">4</span>
</code></pre>
<p>By default, when a single element of a matrix is retrieved, it is returned as a vector of length 1, rather than a matrix 1 x 1.  This behavior can be turned of by setting <code>drop = FALSE</code></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_matrix<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">,</span> drop <span class="token operator">=</span> <span class="token boolean">FALSE</span><span class="token punctuation">]</span> <span class="token comment"># subsetting the first row and first column element</span>
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">1</span>
<span class="token operator">&gt;</span> my_matrix<span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">,</span> drop <span class="token operator">=</span> <span class="token boolean">FALSE</span><span class="token punctuation">]</span> <span class="token comment"># subsetting all rows of the second column but preserving matrix forma</span>
     <span class="token punctuation">[</span><span class="token punctuation">,</span><span class="token number">1</span><span class="token punctuation">]</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">3</span>
<span class="token punctuation">[</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token punctuation">]</span>    <span class="token number">4</span>
</code></pre>
<h4 id="factors">Factors</h4>
<p>The term <em>factor</em> refers to a statistical data type used to store <strong>categorical</strong> variables.  A categorical variable can belong to a limited number of categories.</p>
<p>It is important letting know R whether is dealing with continuous or categorical variable, as the statistical models developed in the future treat both types differently.</p>
<p>A good example of a categorical variable is sex.  In many circumstances, you can limit sex categories to “Male” and “Female”.</p>
<h5 id="factor-function"><code>factor()</code> function</h5>
<p>To create factors in R, it must be used the function <code>factor()</code>.<br>
<u>Steps</u>:</p>
<ol>
<li>Create vector: <code>vector = c("High", "High", "Low", "Low")</code></li>
<li>Encode vector as a factor: <code>factor_vector &lt;- factor(vector)</code></li>
</ol>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> factor_vector <span class="token operator">&lt;-</span> factor<span class="token punctuation">(</span>c<span class="token punctuation">(</span><span class="token string">"yes"</span><span class="token punctuation">,</span> <span class="token string">"no"</span><span class="token punctuation">,</span> <span class="token string">"yes"</span><span class="token punctuation">,</span> <span class="token string">"no"</span><span class="token punctuation">,</span> <span class="token string">"yes"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> factor_vector
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> yes no  yes no  yes
Levels<span class="token operator">:</span> no yes
</code></pre>
<h5 id="types-of-factors-order-attribute">Types of factors: <code>order</code> attribute</h5>
<p>There are two types of categorical variables:</p>
<ul>
<li>nominal categorical variable (does not imply an order)</li>
<li>ordinal categorical variable (have natural ordering)</li>
</ul>
<p>To assign an order to a factor vector, it must be used the <code>order</code> attribute.</p>
<pre class=" language-r"><code class="prism  language-r">vector <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"High"</span><span class="token punctuation">,</span> <span class="token string">"High"</span><span class="token punctuation">,</span> <span class="token string">"Low"</span><span class="token punctuation">,</span> <span class="token string">"Low"</span><span class="token punctuation">)</span>`
factor_vector <span class="token operator">&lt;-</span> factor<span class="token punctuation">(</span>vector<span class="token punctuation">,</span> order <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> levels <span class="token operator">=</span> c <span class="token punctuation">(</span><span class="token string">"Low"</span><span class="token punctuation">,</span><span class="token string">"High"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
</code></pre>
<h5 id="change-the-name-of-the-factor-levels-function">Change the “name” of the factor: <code>levels()</code> function</h5>
<p>Using factors as labels is <em>better</em> than using integers, because they are self describing.</p>
<p>It can be changed the names of the levels, with the levels function.  For example:</p>
<pre class=" language-r"><code class="prism  language-r">genre_vector <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"H"</span><span class="token punctuation">,</span><span class="token string">"H"</span><span class="token punctuation">,</span><span class="token string">"L"</span><span class="token punctuation">,</span><span class="token string">"L"</span><span class="token punctuation">)</span>
levels<span class="token punctuation">(</span>genre_vector<span class="token punctuation">)</span> <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"High"</span><span class="token punctuation">,</span><span class="token string">"Low"</span><span class="token punctuation">)</span>
print<span class="token punctuation">(</span>genre_vector<span class="token punctuation">)</span>
<span class="token comment">#&gt;&gt;&gt; "High", "High", "Low", "Low"</span>

</code></pre>
<h5 id="overview-of-the-content-factors">Overview of the content factors</h5>
<p>We can use <code>table(factor_vector)</code> to assess a frequency count of how many of each level are.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> table<span class="token punctuation">(</span>factor_vector<span class="token punctuation">)</span>
x
 no yes 
  <span class="token number">2</span>   <span class="token number">3</span> 
</code></pre>
<p><code>summary(my_var)</code></p>
<h5 id="order-of-factors">Order of factors</h5>
<p>To convert a vector into an <em>ordinal factor</em>, given that categorie has a natural order, it must take account that <code>factor()</code> function transforms the vector into an unordered factor.<br>
To create an ordered factor we must use two additional arguments:  <code>ordered</code> &amp; <code>levels</code>.</p>
<p>Setting argument <code>ordered</code> to TRUE, indicates that the factor is ordered.  With the argument <code>levels</code> sets the factor in the correct order.</p>
<pre class=" language-r"><code class="prism  language-r">factor<span class="token punctuation">(</span>vector<span class="token punctuation">,</span>
	ordered <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span>
	levels <span class="token operator">=</span> c<span class="token punctuation">(</span><span class="token string">"level_1"</span><span class="token punctuation">,</span><span class="token string">"level_2"</span><span class="token punctuation">,</span><span class="token ellipsis">...</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
</code></pre>
<p>Example:</p>
<pre class=" language-r"><code class="prism  language-r">factor_speed <span class="token operator">&lt;-</span> factor <span class="token punctuation">(</span>speed_vector<span class="token punctuation">,</span> ordered <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> levels <span class="token operator">=</span> c <span class="token punctuation">(</span><span class="token string">"slow"</span><span class="token punctuation">,</span> <span class="token string">"medium"</span><span class="token punctuation">,</span> <span class="token string">"fast"</span><span class="token punctuation">)</span>
</code></pre>
<h4 id="missing-values">Missing values</h4>
<p>Missing values are denoted by NaN for undefined mathematical operations, or by NA for everything else.</p>
<blockquote>
<p>👀 a <code>NaN</code> value is also <code>NA</code>, but the reverse is not true.</p>
</blockquote>
<p>Some useful functions:</p>
<ul>
<li><code>is.na()</code> is used to test for NA. Is a logical vector.</li>
<li><code>is.nan()</code> is used for test for NaN</li>
</ul>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> mis_val <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token number">4</span><span class="token punctuation">,</span> <span class="token number">NaN</span><span class="token punctuation">,</span> <span class="token number">6</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> is.na<span class="token punctuation">(</span>mis_val<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token boolean">FALSE</span> <span class="token boolean">FALSE</span>  <span class="token boolean">TRUE</span> <span class="token boolean">FALSE</span>  <span class="token boolean">TRUE</span> <span class="token boolean">FALSE</span>
<span class="token operator">&gt;</span> is.nan<span class="token punctuation">(</span>mis_val<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token boolean">FALSE</span> <span class="token boolean">FALSE</span> <span class="token boolean">FALSE</span>
</code></pre>
<h4 id="removing-missing-values">Removing missing values</h4>
<h5 id="from-vectors-or-lists">From vectors or lists</h5>
<h6 id="using-is.naobject">using <code>is.na(object)</code></h6>
<p><code>is.na(object)</code> creates a logical vector that can be use to subset the missing (or not missing) values from an object.</p>
<pre class=" language-r"><code class="prism  language-r">my_vector <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token number">5</span><span class="token punctuation">)</span>
na_indices <span class="token operator">&lt;-</span> is.na<span class="token punctuation">(</span>my_vector<span class="token punctuation">)</span>
my_vector<span class="token punctuation">[</span><span class="token operator">!</span>na_indices<span class="token punctuation">]</span>
</code></pre>
<h6 id="using-complete.casesvector_1-vector_2">using <code>complete.cases(vector_1, vector_2)</code></h6>
<p><code>complete.cases</code></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_vector_1 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token number">5</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_vector_2 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"a"</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">,</span> <span class="token string">"d"</span><span class="token punctuation">,</span> <span class="token string">"e"</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> not_na <span class="token operator">&lt;-</span> complete.cases<span class="token punctuation">(</span>my_vector_1<span class="token punctuation">,</span> my_vector_2<span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_vector_1<span class="token punctuation">[</span>not_na<span class="token punctuation">]</span> <span class="token comment"># Returns c(1, 5)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span> <span class="token number">5</span>
<span class="token operator">&gt;</span> my_vector_2<span class="token punctuation">[</span>not_na<span class="token punctuation">]</span> <span class="token comment"># Returns c("a", "e")</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"a"</span> <span class="token string">"e"</span>

</code></pre>
<h5 id="from-dataframes">From dataframes</h5>
<p>It can be use <code>complete.cases()</code> to remove NA rows (with NA in any column).</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> airquality_data <span class="token operator">&lt;-</span> airquality <span class="token punctuation">[</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">6</span><span class="token punctuation">,</span><span class="token punctuation">]</span>
<span class="token operator">&gt;</span> airquality_data
  Ozone Solar.R Wind Temp Month Day
<span class="token number">1</span>    <span class="token number">41</span>     <span class="token number">190</span>  <span class="token number">7.4</span>   <span class="token number">67</span>     <span class="token number">5</span>   <span class="token number">1</span>
<span class="token number">2</span>    <span class="token number">36</span>     <span class="token number">118</span>  <span class="token number">8.0</span>   <span class="token number">72</span>     <span class="token number">5</span>   <span class="token number">2</span>
<span class="token number">3</span>    <span class="token number">12</span>     <span class="token number">149</span> <span class="token number">12.6</span>   <span class="token number">74</span>     <span class="token number">5</span>   <span class="token number">3</span>
<span class="token number">4</span>    <span class="token number">18</span>     <span class="token number">313</span> <span class="token number">11.5</span>   <span class="token number">62</span>     <span class="token number">5</span>   <span class="token number">4</span>
<span class="token number">5</span>    <span class="token keyword">NA</span>      <span class="token keyword">NA</span> <span class="token number">14.3</span>   <span class="token number">56</span>     <span class="token number">5</span>   <span class="token number">5</span>
<span class="token number">6</span>    <span class="token number">28</span>      <span class="token keyword">NA</span> <span class="token number">14.9</span>   <span class="token number">66</span>     <span class="token number">5</span>   <span class="token number">6</span>
<span class="token operator">&gt;</span> not_na_rows <span class="token operator">&lt;-</span> complete.cases<span class="token punctuation">(</span>airquality_data<span class="token punctuation">)</span>
<span class="token operator">&gt;</span> airquality_data<span class="token punctuation">[</span>not_na_rows<span class="token punctuation">,</span> <span class="token punctuation">]</span> <span class="token comment"># Returns only the rows without any NAs</span>
  Ozone Solar.R Wind Temp Month Day
<span class="token number">1</span>    <span class="token number">41</span>     <span class="token number">190</span>  <span class="token number">7.4</span>   <span class="token number">67</span>     <span class="token number">5</span>   <span class="token number">1</span>
<span class="token number">2</span>    <span class="token number">36</span>     <span class="token number">118</span>  <span class="token number">8.0</span>   <span class="token number">72</span>     <span class="token number">5</span>   <span class="token number">2</span>
<span class="token number">3</span>    <span class="token number">12</span>     <span class="token number">149</span> <span class="token number">12.6</span>   <span class="token number">74</span>     <span class="token number">5</span>   <span class="token number">3</span>
<span class="token number">4</span>    <span class="token number">18</span>     <span class="token number">313</span> <span class="token number">11.5</span>   <span class="token number">62</span>     <span class="token number">5</span>   <span class="token number">4</span>
</code></pre>
<h3 id="subsetting">Subsetting</h3>
<p>There are a number of operators used to extract subsets of R objects.</p>
<ul>
<li><code>[]</code> return an object of the same class as the original</li>
<li><code>[[]]</code> extract elements of a list or a data frame.  It can only extract a single element, and the object return could be anything (not necessarily a list or dataframe).</li>
<li><code>$</code> is used to extract elements of a list or a dataframe by name</li>
</ul>
<p><strong>Partial matching</strong></p>
<p>Partial matching of names is allowed with <code>[[]]</code> and <code>$</code>.  Allows to subset an object, only specifying part of the name as “looking chain”, using <code>exact = FALSE</code> attribute.</p>
<p>_For example, _<br>
<code>my_list[["beggining_of_component_name", exact = FALSE]]</code><br>
<code>my_list$beggining_of_component_name</code></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> my_list <span class="token operator">&lt;-</span> list<span class="token punctuation">(</span>numbers <span class="token operator">=</span> <span class="token number">1</span><span class="token operator">:</span><span class="token number">5</span><span class="token punctuation">,</span> letters <span class="token operator">=</span> letters<span class="token punctuation">[</span><span class="token number">1</span><span class="token operator">:</span><span class="token number">5</span><span class="token punctuation">]</span><span class="token punctuation">)</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token string">"n"</span><span class="token punctuation">,</span> exact <span class="token operator">=</span> <span class="token boolean">FALSE</span><span class="token punctuation">]</span><span class="token punctuation">]</span> <span class="token comment"># This will return the 'numbers' element of the list</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span> <span class="token number">2</span> <span class="token number">3</span> <span class="token number">4</span> <span class="token number">5</span>
<span class="token operator">&gt;</span> my_list<span class="token punctuation">[</span><span class="token punctuation">[</span><span class="token string">"l"</span><span class="token punctuation">,</span> exact <span class="token operator">=</span> <span class="token boolean">FALSE</span><span class="token punctuation">]</span><span class="token punctuation">]</span> <span class="token comment"># This will return the 'letters' element of the list</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"a"</span> <span class="token string">"b"</span> <span class="token string">"c"</span> <span class="token string">"d"</span> <span class="token string">"e"</span>
<span class="token operator">&gt;</span> my_list<span class="token operator">$</span>n
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">1</span> <span class="token number">2</span> <span class="token number">3</span> <span class="token number">4</span> <span class="token number">5</span>
</code></pre>
<h3 id="vectorized-operations">Vectorized operations</h3>
<p>Many operations in R are <em>vectorized</em>, making code more efficiente, concise and easier to read.</p>
<p><strong>Sum wise</strong><br>
<em>For example,</em><br>
if i have two vectors:</p>
<pre class=" language-r"><code class="prism  language-r">x <span class="token operator">&lt;-</span> <span class="token number">1</span><span class="token operator">:</span><span class="token number">2</span>
y <span class="token operator">&lt;-</span> <span class="token number">3</span><span class="token operator">:</span><span class="token number">4</span>
x <span class="token operator">+</span> y 
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">4</span> <span class="token number">6</span>
</code></pre>
<p>Also:</p>
<pre class=" language-r"><code class="prism  language-r">x <span class="token operator">*</span> y
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span> <span class="token number">8</span> 
</code></pre>
<p><strong>Applied condition</strong></p>
<pre class=" language-r"><code class="prism  language-r">x <span class="token operator">&lt;-</span> <span class="token number">1</span><span class="token operator">:</span><span class="token number">2</span>
x <span class="token operator">&gt;</span><span class="token number">1</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token boolean">FALSE</span> <span class="token boolean">TRUE</span>
</code></pre>
<h2 id="dataframes">Dataframes</h2>
<p>Dataframes works with datasets that contain different data types instead of only one, like in matrices. A data frame has the variables of a dataset as columns and the observations as rows.</p>
<h3 id="dataframe-creation">Dataframe creation</h3>
<h4 id="create-from-vectors-data.frame">Create from vectors <code>data.frame()</code></h4>
<pre class=" language-r"><code class="prism  language-r">vec1 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token string">"A"</span><span class="token punctuation">,</span> <span class="token string">"B"</span><span class="token punctuation">,</span> <span class="token string">"C"</span><span class="token punctuation">)</span>
vec2 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span>
vec3 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span> <span class="token boolean">FALSE</span><span class="token punctuation">)</span>
vec4 <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token number">NaN</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">)</span>
df <span class="token operator">&lt;-</span> data.frame<span class="token punctuation">(</span><span class="token string">"col1"</span> <span class="token operator">=</span> vec1<span class="token punctuation">,</span> <span class="token string">"col2"</span> <span class="token operator">=</span> vec2<span class="token punctuation">,</span> <span class="token string">"col3"</span> <span class="token operator">=</span> vec3<span class="token punctuation">,</span> <span class="token string">"col4"</span> <span class="token operator">=</span> vec4<span class="token punctuation">)</span>
</code></pre>
<h4 id="reading-and-writing-tabular-data">Reading and writing tabular data</h4>
<h3 id="dataframe-information">Dataframe information</h3>
<h4 id="head-and-tail">Head and tail</h4>
<p>The function <a href="http://www.rdocumentation.org/packages/utils/functions/head"><code>head()</code></a> enables you to show the first observations of a data frame. Similarly, the function <a href="http://www.rdocumentation.org/packages/utils/functions/head"><code>tail()</code></a> prints out the last observations in your dataset.</p>
<h4 id="column-and-row-names">Column and row names</h4>
<p>Column names: <code>colnames(df)</code><br>
Row names: <code>row.names(df)</code></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> row.names<span class="token punctuation">(</span>df<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"1"</span> <span class="token string">"2"</span> <span class="token string">"3"</span>
<span class="token operator">&gt;</span> colnames<span class="token punctuation">(</span>df<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token string">"col1"</span> <span class="token string">"col2"</span> <span class="token string">"col3"</span> <span class="token string">"col4"</span>
</code></pre>
<p><a href="https://www.statology.org/r-get-column-names/">Reference</a></p>
<h4 id="dimension">Dimension</h4>
<p>To get dimension of the dataframe we can use <code>nrow(df)</code> and <code>ncol(df)</code> functions.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> nrow<span class="token punctuation">(</span>df<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span>
<span class="token operator">&gt;</span> ncol<span class="token punctuation">(</span>df<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">4</span>

</code></pre>
<p>Or, more elegantly <code>dim(df)</code></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token operator">&gt;</span> dim<span class="token punctuation">(</span>df<span class="token punctuation">)</span>
<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span> <span class="token number">3</span> <span class="token number">4</span>
</code></pre>
<h4 id="overview">Overview</h4>
<p>Another method that is often used to get a rapid overview of your data is the function <a href="http://www.rdocumentation.org/packages/utils/functions/str"><code>str()</code></a>. The function <a href="http://www.rdocumentation.org/packages/utils/functions/str"><code>str()</code></a> shows you the structure of your dataset.</p>
<h3 id="dataframe-selection">Dataframe selection</h3>
<h4 id="using-rowcol-numbers">Using row/col numbers</h4>
<p>You select elements from a data frame with the help of square brackets <code>[ ]</code>. By using a comma, you can indicate what to select from the rows and the columns respectively. For example:</p>
<ul>
<li><code>my_df[1,2]</code> selects the value at the first row and second column in <code>my_df</code>.</li>
<li><code>my_df[1:3,2:4]</code> selects rows 1, 2, 3 and columns 2, 3, 4 in <code>my_df</code>.<br>
To select all elements of a row or column. For example, <code>my_df[1, ]</code> selects all elements of the first row.</li>
</ul>
<h4 id="using-col-names">Using col names</h4>
<p>Instead of using numerics to select elements of a data frame, you can also use the variable names to select columns of a data frame.</p>
<p>Suppose you want to select the first three elements of the <code>type</code> column. One way to do this is: <code>my_df[1:3,"type"]</code></p>
<h4 id="selecting-a-column-using-">Selecting a column using <code>$</code></h4>
<p>If you want to select all elements of the variable specific column, for example, both of these will do the trick:</p>
<pre class=" language-r"><code class="prism  language-r">my_df<span class="token punctuation">[</span><span class="token punctuation">,</span>int<span class="token punctuation">]</span> <span class="token comment">#where int is the number of the column</span>
my_df<span class="token punctuation">[</span><span class="token punctuation">,</span>my_column<span class="token punctuation">]</span>
my_df<span class="token operator">$</span>my_column
</code></pre>
<h4 id="filtering-columns-by-values">Filtering columns by values</h4>
<h5 id="simple-filtering">Simple filtering</h5>
<h6 id="using-tf-column-filter">Using T/F column filter</h6>
<pre class=" language-r"><code class="prism  language-r">df<span class="token punctuation">[</span>df<span class="token operator">$</span>filter_column <span class="token operator">==</span> <span class="token boolean">TRUE</span><span class="token punctuation">,</span><span class="token punctuation">]</span>
</code></pre>
<h6 id="using-subset">Using subset</h6>
<pre class=" language-r"><code class="prism  language-r">subset<span class="token punctuation">(</span>my_df<span class="token punctuation">,</span> subset <span class="token operator">=</span> condition<span class="token punctuation">)</span>

<span class="token comment"># Condition can be</span>
<span class="token comment"># my_column &lt; int</span>
</code></pre>
<p>The first argument of <a href="http://www.rdocumenttion.org/packages/base/functions/subset"><code>subset()</code></a> specifies the dataset for which you want a subset. By adding the second argument, you give R the necessary information and conditions to select the correct subset.</p>
<h5 id="multiple-condition">Multiple condition</h5>
<p><a href="https://sparkbyexamples.com/r-programming/r-filter-data-frame-by-multiple-conditions/#:~:text=You%20can%20use%20df%5B%5D%20notation%20without%20which%28%29%20to,if%20both%20conditions%20are%20TRUE%20.">Resource</a></p>
<h6 id="using-df-to-filter-by-multiple-conditions">Using df[] to Filter by Multiple Conditions</h6>
<p>You can use df[] notation without which() to implement the filtering of the data frame by multiple conditions. To filter rows in a data frame based on multiple conditions on column values, use the logical AND operator. This operator combines conditions using the &amp; symbol and returns TRUE if both conditions are TRUE.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># Fiter the data frame by multiple conditions</span>
<span class="token comment"># using df[] without which()</span>
fil_df <span class="token operator">&lt;-</span> df<span class="token punctuation">[</span>df<span class="token operator">$</span>col1 <span class="token operator">==</span> <span class="token string">'F'</span> <span class="token operator">&amp;</span> df<span class="token operator">$</span>state1 <span class="token percent-operator operator">%in%</span> c<span class="token punctuation">(</span><span class="token string">'PH'</span><span class="token punctuation">,</span> <span class="token keyword">NA</span><span class="token punctuation">)</span><span class="token punctuation">,</span><span class="token punctuation">]</span>
print<span class="token punctuation">(</span><span class="token string">"After filtering the data frame:"</span><span class="token punctuation">)</span>
fil_df
</code></pre>
<h6 id="filter-rows-by-multiple-conditions-using-df-with-which">Filter Rows by Multiple Conditions using df[] with which()</h6>
<p>Alternatively, you can use the df[] notation along with the which() function to filter the data frame by multiple conditions using the row indices obtained from the which() function. This effectively filters the data frame based on the specified conditions.<br>
To filter rows in a data frame based on multiple conditions, use the logical OR operator. This operator combines conditions using the | symbol and returns TRUE if at least one of the conditions is TRUE.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># Fiter the data frame by multiple conditions</span>
<span class="token comment"># using df[] with which()</span>
fil_df <span class="token operator">&lt;-</span> df<span class="token punctuation">[</span>which<span class="token punctuation">(</span>df<span class="token operator">$</span>col1<span class="token operator">==</span> <span class="token string">'F'</span> <span class="token operator">|</span> df<span class="token operator">$</span>col2 <span class="token operator">!=</span> <span class="token string">'CA'</span><span class="token punctuation">)</span><span class="token punctuation">,</span><span class="token punctuation">]</span> 
print<span class="token punctuation">(</span><span class="token string">"After filtering the data frame:"</span><span class="token punctuation">)</span>
fil_df
</code></pre>
<h6 id="using-subset-1">Using subset</h6>
<p>Finally, you can use the subset() of the R base function to filter the data frame based on multiple conditions. This function accepts the given data frame as the first argument and an expression as the second argument.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># subset by multiple conditions using |</span>
fil_df <span class="token operator">&lt;-</span> subset<span class="token punctuation">(</span>df<span class="token punctuation">,</span> col1<span class="token operator">==</span> <span class="token string">'F'</span> <span class="token operator">|</span> col2 <span class="token operator">!=</span> <span class="token string">'CA'</span><span class="token punctuation">)</span><span class="token comment"># subset by multiple conditions using &amp;</span>
fil_df <span class="token operator">&lt;-</span> subset<span class="token punctuation">(</span>df<span class="token punctuation">,</span> gender <span class="token operator">==</span> <span class="token string">'F'</span> <span class="token operator">&amp;</span> state <span class="token percent-operator operator">%in%</span> c<span class="token punctuation">(</span><span class="token string">'PH'</span><span class="token punctuation">,</span><span class="token keyword">NA</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
print<span class="token punctuation">(</span><span class="token string">"After fitering the data frame:"</span><span class="token punctuation">)</span>
fil_df 
</code></pre>
<h3 id="dataframe-manipulation">Dataframe Manipulation</h3>
<h4 id="creating-new-columns">Creating new columns</h4>
<h5 id="assigning-a-value-or-a-function-of-other-columns">Assigning a value or a function of other columns</h5>
<p>If we want to create a column with an specific value we just assign it:  <code>df$new_col &lt;- &lt;int&gt; or &lt;"string"&gt;</code>.<br>
If we want to use the values of other columns we assign it calling for the specific column value:  <code>df$new_col &lt;- df$old_col * &lt;int&gt;</code> or <code>df$new_col &lt;- df$old_col1 * df$old_col2</code></p>
<h5 id="based-on-condition">Based on condition</h5>
<p>If we want to create a column based on conditions over other columns in the dataframe we can use <code>ifelse()</code> function.<br>
This function has three arguments:</p>
<ul>
<li>Logical condition &lt;log_con&gt; (for example: <code>df$col_a &gt;df$col_b</code>)</li>
<li>Value if logical condition is true &lt;val_tru&gt; (for example: <code>df$col_a</code> or <code>&lt;int&gt;</code>)</li>
<li>Value if logical condition is false &lt;val_fls&gt; (for example: <code>df$col_b</code> or <code>&lt;int&gt;</code>)</li>
</ul>
<pre class=" language-r"><code class="prism  language-r">df<span class="token operator">$</span>new_col <span class="token operator">&lt;-</span> ifelse<span class="token punctuation">(</span><span class="token operator">&lt;</span>log_con<span class="token operator">&gt;</span><span class="token punctuation">,</span> <span class="token operator">&lt;</span>val_tru<span class="token operator">&gt;</span><span class="token punctuation">,</span> <span class="token operator">&lt;</span>val_fls<span class="token operator">&gt;</span><span class="token punctuation">)</span>
</code></pre>
<h5 id="creating-dummies">Creating dummies</h5>
<p>We may use <code>fastDummies</code>library, to create easy dummies columns.  we can use the <code>dummy_cols</code> function, with the argument <code>select_columns = my_column</code> to create easy dummies.<br>
It will be created several columns (as least two columns) where each column have as values (1, 0), and the name of the column illustrate what “1” means.</p>
<pre class=" language-r"><code class="prism  language-r">library<span class="token punctuation">(</span>fastDummies<span class="token punctuation">,</span> quietly <span class="token operator">=</span> <span class="token boolean">TRUE</span><span class="token punctuation">)</span>
dummy_cols<span class="token punctuation">(</span>df<span class="token punctuation">,</span> select_columns <span class="token operator">=</span> <span class="token string">"my_column"</span>
</code></pre>
<h4 id="sorting">Sorting</h4>
<p>In data analysis you can sort your data according to a certain variable in the dataset. In R, this is done with the help of the function <a href="http://www.rdocumentation.org/packages/base/functions/order"><code>order()</code></a>.</p>
<p><a href="http://www.rdocumentation.org/packages/base/functions/order"><code>order()</code></a> is a function that gives you the ranked position of each element when it is applied on a variable, such as a vector for example:</p>
<p><strong>Sorting a vector</strong></p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># Sorting a vector</span>
a <span class="token operator">&lt;-</span> c<span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">,</span> <span class="token number">10</span><span class="token punctuation">,</span> <span class="token number">1000</span><span class="token punctuation">)</span>

<span class="token comment"># - First step: define order</span>
order<span class="token punctuation">(</span>a<span class="token punctuation">)</span>
<span class="token comment"># &gt;&gt;[1] 2 1 3</span>
<span class="token comment"># - Second step: reshuffle</span>
a<span class="token punctuation">[</span>order<span class="token punctuation">(</span>a<span class="token punctuation">)</span><span class="token punctuation">]</span>
<span class="token comment">#&gt;&gt;[1]   10  100 1000</span>
</code></pre>
<p><strong>Sorting a dataframe by a column</strong></p>
<pre class=" language-r"><code class="prism  language-r">my_df<span class="token punctuation">[</span>order<span class="token punctuation">(</span>my_df<span class="token operator">$</span>my_column<span class="token punctuation">)</span><span class="token punctuation">,</span><span class="token punctuation">]</span>
</code></pre>
<h3 id="dataframe-grouping">Dataframe Grouping</h3>
<h4 id="àggregate-function"><code>àggregate</code> function</h4>
<p><a href="https://www.geeksforgeeks.org/how-to-use-aggregate-function-in-r/#:~:text=aggregate%28%29%20function%20is%20used,max%20etc.&amp;text=dataframe%20is%20the%20input%20dataframe.">Reference</a></p>
<p><code>aggregate()</code> function is used to get the summary statistics of the data by group. The statistics include mean, min, sum. max etc.</p>
<pre class=" language-r"><code class="prism  language-r"><span class="token comment"># aggregate() syntax</span>
aggregate<span class="token punctuation">(</span>dataframe<span class="token operator">$</span>aggregate_column<span class="token punctuation">,</span> list<span class="token punctuation">(</span>dataframe<span class="token operator">$</span>group_column<span class="token punctuation">)</span><span class="token punctuation">,</span> FUN<span class="token punctuation">)</span>
</code></pre>
<p>where:</p>
<ul>
<li>dataframe is the input dataframe.</li>
<li>aggregate_column is the column to be aggregated in the dataframe.</li>
<li>group_column is the column to be grouped with FUN.<br>
FUN represents sum/mean/min/ max.</li>
</ul>
<hr class="footnotes-sep">
<section class="footnotes">
<ol class="footnotes-list">
<li id="fn1" class="footnote-item"><p>Take into account that <code>[[]]</code>operator can be used with computed indices, <code>$</code> can only be used with literal names. <a href="#fnref1" class="footnote-backref">↩︎</a> <a href="#fnref1:1" class="footnote-backref">↩︎</a></p>
</li>
</ol>
</section>

    </div>
  </div>
</body>

</html>

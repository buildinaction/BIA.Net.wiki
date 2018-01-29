<h1 style="text-align: center;">BIA.Net.Model</h1>
<p>&#160;</p>
<p>The package BIA.Net.Model contains mainly the class:</p>
<ul>
   <li>
      <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TGenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">ProjectDBContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">ProjectDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt; : </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">IGenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">ProjectDBContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;</font></font></li>
   <li>
      <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ProjectDBContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;</font></font></li>
   <li>
      <font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TGenericContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ProjectDBContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">ProjectDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;</font></font></font></li>
   <li>
      <font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TGenericTransaction</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ProjectDBContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">ProjectDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font></font></li>
</ul>
<p>Those classes offer advanced functionnalities for entity framework:</p>
<ul>
   <li>Four filters context (All, Read, Write, Delete)</li>
   <li>Standard manipulation function.</li>
   <li>
   </li>
</ul>
<p>It requiered to have an entityframework model. </p>
<h1>Usage of TGenericRepository, TGenericContext&#160;and TDBContainer</h1>
<p>=&gt; In your project create an entityframework model change the template who generate entity classe&#160;to make inherit this classes of 
   <font color="#2b91af" face="Consolas" size="2">ObjectRemap. 
      <span class="ms-rteThemeForeColor-2-0">Sample 
         <a href="/COM/dotNet/Shared%20Documents/Development%20Framework/BIA/ProjectDB.tt">here</a></span></font></p>
<ul>
   <li>in following sample the name of the Entity Container is : ZZProjectNameZZDBContainer</li>
</ul>
<p>=&gt;Add&#160;mapping classes to use easily those template :</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">    </font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Mapping class for database container to hide generic implementation usage of generic context.<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                     <font color="#808080" face="Consolas" size="2">
                        <font color="#808080" face="Consolas" size="2">
                           <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#0000ff" face="Consolas" size="2">
                                 <font color="#0000ff" face="Consolas" size="2">
                                    <font color="#0000ff" face="Consolas" size="2">class</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">DBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> : </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">TDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ZZProjectNameZZDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;<br/><font face="Consolas" size="2"><font face="Consolas" size="2">{ </font></font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">
                  <font face="Consolas" size="2">    }</font></font></font></font></font></font></p>
<font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font></font></font></font></font>
<p>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">    </font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Mapping class to hide generic implementation usage of generic context.<br/></font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                     <font color="#808080" face="Consolas" size="2">
                        <font color="#808080" face="Consolas" size="2">
                           <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#0000ff" face="Consolas" size="2">
                                 <font color="#0000ff" face="Consolas" size="2">
                                    <font color="#0000ff" face="Consolas" size="2">class</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">GenericContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> : </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">TGenericContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ZZProjectNameZZDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">DBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;<br/><font face="Consolas" size="2"><font face="Consolas" size="2">{ </font></font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">
                  <font face="Consolas" size="2">    }</font></font></font></font></font></font></p>
<font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font></font></font></font></font>
<p>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">    </font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Generic repository class for Starlings application context.</font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> 
                     <br/>
                     <font color="#808080" face="Consolas" size="2">
                        <font color="#808080" face="Consolas" size="2">
                           <font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                     <font color="#808080" face="Consolas" size="2">
                        <font color="#808080" face="Consolas" size="2">
                           <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                              <font color="#808080" face="Consolas" size="2">
                                 <font color="#808080" face="Consolas" size="2">
                                    <font color="#808080" face="Consolas" size="2">&lt;typeparam name=&quot;</font></font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">T</font></font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&quot;&gt;</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2">Type of entity handle by the repository.</font></font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&lt;/typeparam&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                                       <font color="#0000ff" face="Consolas" size="2">
                                          <font color="#0000ff" face="Consolas" size="2">
                                             <font color="#0000ff" face="Consolas" size="2">partial</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                                       <font color="#0000ff" face="Consolas" size="2">
                                          <font color="#0000ff" face="Consolas" size="2">
                                             <font color="#0000ff" face="Consolas" size="2">class</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                                       <font color="#2b91af" face="Consolas" size="2">
                                          <font color="#2b91af" face="Consolas" size="2">
                                             <font color="#2b91af" face="Consolas" size="2">GenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">T</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt; : </font></font>
                                       <font color="#2b91af" face="Consolas" size="2">
                                          <font color="#2b91af" face="Consolas" size="2">
                                             <font color="#2b91af" face="Consolas" size="2">TGenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">T</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                                       <font color="#2b91af" face="Consolas" size="2">
                                          <font color="#2b91af" face="Consolas" size="2">
                                             <font color="#2b91af" face="Consolas" size="2">ZZProjectNameZZDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                                       <font color="#2b91af" face="Consolas" size="2">
                                          <font color="#2b91af" face="Consolas" size="2">
                                             <font color="#2b91af" face="Consolas" size="2">DBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">where</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                                             <font color="#2b91af" face="Consolas" size="2">
                                                <font color="#2b91af" face="Consolas" size="2">
                                                   <font color="#2b91af" face="Consolas" size="2">T</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> : </font></font>
                                             <font color="#2b91af" face="Consolas" size="2">
                                                <font color="#2b91af" face="Consolas" size="2">
                                                   <font color="#2b91af" face="Consolas" size="2">ObjectRemap</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                                             <font color="#0000ff" face="Consolas" size="2">
                                                <font color="#0000ff" face="Consolas" size="2">
                                                   <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">()<br/><font face="Consolas" size="2"><font face="Consolas" size="2">{<br/>&#160;&#160;&#160; /<font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">//</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                                                         <font color="#808080" face="Consolas" size="2">
                                                            <font color="#808080" face="Consolas" size="2">
                                                               <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Initializes a new instance of the </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;see cref=&quot;</font></font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">GenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">{</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">T</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">}</font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&quot;/&gt;</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> class, using the provided key identifier to retrieve the context.<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;param name=&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">contextKey</font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&quot;&gt;</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2">The key identifier to use for appropriate context usage.</font></font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&lt;/param&gt;</font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> GenericRepository(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Guid</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> contextKey)<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>: </font></font>
                                                                                                   <font color="#0000ff" face="Consolas" size="2">
                                                                                                      <font color="#0000ff" face="Consolas" size="2">
                                                                                                         <font color="#0000ff" face="Consolas" size="2">base</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">(contextKey)<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>{ </font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font color="#008000" face="Consolas" size="2">
      <font color="#008000" face="Consolas" size="2">
         <font color="#008000" face="Consolas" size="2">
            <font color="#808080" face="Consolas" size="2">
               <font color="#808080" face="Consolas" size="2">
                  <font color="#808080" face="Consolas" size="2">
                     <font face="Consolas" size="2">
                        <font face="Consolas" size="2">
                           <font face="Consolas" size="2">        
                              <font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>}</font></font></font></font></font></font></font></font></font></p>
<font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font></font></font></font></font></font></font></font>
<p>&#160;</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">        </font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">
            <font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Initializes a new instance of the </font></font></font>
            <font color="#808080" face="Consolas" size="2">
               <font color="#808080" face="Consolas" size="2">
                  <font color="#808080" face="Consolas" size="2">&lt;see cref=&quot;</font></font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">GenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">{</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">T</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">}</font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&quot;/&gt;</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> class, using the provided context.<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font></font></font></font></font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
            <font color="#808080" face="Consolas" size="2">
               <font color="#808080" face="Consolas" size="2">
                  <font color="#808080" face="Consolas" size="2">&lt;param name=&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">dbcontainer</font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&quot;&gt;</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2">The container to use as context.</font></font></font><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&lt;/param&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> GenericRepository(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">DBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> dbcontainer)<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>: </font></font>
                           <font color="#0000ff" face="Consolas" size="2">
                              <font color="#0000ff" face="Consolas" size="2">
                                 <font color="#0000ff" face="Consolas" size="2">base</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">(dbcontainer)<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>{ </font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">
                  <font face="Consolas" size="2">        
                     <font color="#808080" face="Consolas" size="2">&#160;&#160;&#160; </font>}</font></font></font></font></font></font></p>
<font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"> 
                  <p>    }</p></font></font></font></font></font></font>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">    </font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">&lt;summary&gt;<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Generic transaction class.<br/><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font></font></font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> </font></font></font>
                     <font color="#808080" face="Consolas" size="2">
                        <font color="#808080" face="Consolas" size="2">
                           <font color="#808080" face="Consolas" size="2">&lt;/summary&gt;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">public</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#0000ff" face="Consolas" size="2">
                                 <font color="#0000ff" face="Consolas" size="2">
                                    <font color="#0000ff" face="Consolas" size="2">class</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">GenericTransaction</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> : </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">TGenericTransaction</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">ZZProjectNameZZDBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                              <font color="#2b91af" face="Consolas" size="2">
                                 <font color="#2b91af" face="Consolas" size="2">
                                    <font color="#2b91af" face="Consolas" size="2">DBContainer</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;<br/><font face="Consolas" size="2"><font face="Consolas" size="2">{ </font></font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2">
      <font color="#808080" face="Consolas" size="2">
         <font color="#808080" face="Consolas" size="2">
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">
                  <font face="Consolas" size="2">    }</font></font></font></font></font></font></p>
<p>&#160;</p>
<p>=&gt; Acces to the repository and entity elements&#160;:</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">//</font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Initialize one time the context =&gt; the context key can be use for several repository creations</font></font></font><br/>Guid</font></font></font> contextTempGuid = 
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">Guid</font></font></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.NewGuid();<br/><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">GenericContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Init(contextKey);</font></font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Create&#160;a repository based on&#160;an Entity Classe (here: MyEntity)&#160;</font></font></font><br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">GenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt; </font></font>Repository = </font></font>
               <font color="#0000ff" face="Consolas" size="2">
                  <font color="#0000ff" face="Consolas" size="2">
                     <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
               <font color="#2b91af" face="Consolas" size="2">
                  <font color="#2b91af" face="Consolas" size="2">
                     <font color="#2b91af" face="Consolas" size="2">GenericRepository</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;(<font face="Consolas" size="2">contextKey</font>);</font></font></font></font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">... Initialization option ....</font></font></font></font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#808080" face="Consolas" size="2">///</font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Acces to element<br/></font></font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">IQueryable</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; query = Repository.GetStandardQuery();<br/><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">List</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; list = query.ToList();</font></font></font></font></font></font></p>
<p>
   <font color="#808080" face="Consolas" size="2">///</font><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"><font color="#008000" face="Consolas" size="2"> Dispose the context =&gt; it dispose all repository created with this key</font></font></font><br/><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
   <font color="#2b91af" face="Consolas" size="2">
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">BusinessContext</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Dispose(</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">contextKey</font>);</font></font><br/></p>
<p>=&gt; Use Context filter :</p>
<p>You can use context filter to filter elements that can be read, update, delete. There is 4 filters property in the classe 
   <font color="#2b91af" face="Consolas" size="2">GenericRepository</font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;</font></font>&#160;:</p>
<font face="Consolas" size="2"><font face="Consolas" size="2">
      <ul>
         <li>
            <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Expression</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Func</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">
                  <font color="#0000ff" face="Consolas" size="2">bool</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;&gt; </font></font>FilterContextAll (if not define return all) =&gt;&#160;corresponding access flag : 
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">
                  <font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.All</font></font></li>
         <li>
            <font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Expression</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Func</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
                  <font color="#0000ff" face="Consolas" size="2">
                     <font color="#0000ff" face="Consolas" size="2">
                        <font color="#0000ff" face="Consolas" size="2">bool</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;&gt; </font></font>FilterContextRead (= FilterContextAll if not define)&#160;=&gt;&#160;corresponding access flag : 
                  <font color="#2b91af" face="Consolas" size="2">
                     <font color="#2b91af" face="Consolas" size="2">
                        <font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Read</font></font></font></font></li>
         <li>
            <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Expression</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Func</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">
                  <font color="#0000ff" face="Consolas" size="2">bool</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;&gt; </font></font>FilterContextWrite (= FilterContextRead if not define)&#160;=&gt;&#160;corresponding access flag : 
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">
                  <font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Write</font></font></li>
         <li>
            <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Expression</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Func</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">
                  <font color="#0000ff" face="Consolas" size="2">bool</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;&gt; </font></font>FilterContextDelete&#160;(= FilterContextDelete if not define)&#160;=&gt;&#160;corresponding access flag : 
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">
                  <font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Delete</font></font></li>
      </ul></font></font>
<p>After the creation of the repository you can define tose filter, by using a Linq expression&#160;(this expression should be base on relations of your Entity&#160;) ex :</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">            Repository.FilterContextRead = s =&gt; </font></font>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">s.Members.Any(m =&gt; m.AspNetUser.Id == userId);<br/><font face="Consolas" size="2"><font face="Consolas" size="2">Repository.FilterContextWrite = s =&gt; </font></font>
         <font face="Consolas" size="2">
            <font face="Consolas" size="2">s.Members.Any(m =&gt; m.AspNetUser.Id == userId &amp;&amp; m.MemberRole.Any(mr =&gt; mr.Id == </font></font>
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">Constants</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.MemberRoleSiteAdmin));</font></font></font></font></p>
<p>Now when you&#160;get the query you will have a different result, depending on the flag you passe in parameter:</p>
<p>
   <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">IQueryable</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; query = Repository.GetStandardQuery(<font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Read</font></font>);<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">List</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; list = query.ToList();&#160;&#160; =&gt; This return the list of all element filter by FilterContextRead</font></font></font></font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">-----------------------------------------------</font></font></font></font></font></font></p>
<p>
   <font color="#2b91af" face="Consolas" size="2">IQueryable</font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; query = Repository.GetStandardQuery(<font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">AccessMode</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Write</font></font>);<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">List</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&gt; list = query.ToList();&#160;&#160; =&gt; This return the list of all element filter by FilterContextWrite</font></font></font></font></font></font></p>
<p>&#160;...</p>
<p>=&gt; Standard manipulation&#160;function</p>
<ul>
   <li>&#160;<font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
      <font face="Consolas" size="2">
         <font face="Consolas" size="2">Insert(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> entity, </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">GenericRepositoryParmeter</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> param = </font></font>
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">
            <font color="#0000ff" face="Consolas" size="2">null</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)&#160;=&gt;</font></font> insert an element ex:</li>
</ul>
<p>
   <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> entity = </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
   <font color="#2b91af" face="Consolas" size="2">
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">();<br/><font face="Consolas" size="2"><font face="Consolas" size="2">entity.Name = &quot;MyName&quot;;<br/><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>entityInsered = Repository.Insert(entity);</font></font></font></font></font></font></p>
<ul>
   <li>
      <font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">UpdateValues(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Entity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> entity, </font></font>
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">
                  <font color="#2b91af" face="Consolas" size="2">List</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">string</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt; valuesToUpdate);</font></font>&#160;=&gt; update a list of values in the entity, ONLY if the entity match with &quot;<font face="Consolas" size="2">FilterContextWrite&quot; </font>:</font></font></li>
</ul>
<p>
   <font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>entity = </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>();<br/><font face="Consolas" size="2">entity.Name = 
            <font face="Consolas" size="2">&quot;MyNewName&quot;;<br/><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>entityUpdated = Repository.UpdateValues(entity, </font></font></font>
            <font face="Consolas" size="2">
               <font face="Consolas" size="2">
                  <font face="Consolas" size="2">
                     <font face="Consolas" size="2"> </font></font>
                  <font color="#0000ff" face="Consolas" size="2">
                     <font color="#0000ff" face="Consolas" size="2">
                        <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
                  <font color="#2b91af" face="Consolas" size="2">
                     <font color="#2b91af" face="Consolas" size="2">
                        <font color="#2b91af" face="Consolas" size="2">List</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&lt;</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">string</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&gt;() { </font></font>
                  <font color="#0000ff" face="Consolas" size="2">
                     <font color="#0000ff" face="Consolas" size="2">
                        <font color="#0000ff" face="Consolas" size="2">nameof</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">(</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font>.<font face="Consolas" size="2">Name</font>) }</font></font></font></font>);<br/><font face="Consolas" size="2"><font face="Consolas" size="2">            System.Diagnostics.</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Debug</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Assert(entityUpdated != </font></font>
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">
                  <font color="#0000ff" face="Consolas" size="2">null</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
            <font color="#a31515" face="Consolas" size="2">
               <font color="#a31515" face="Consolas" size="2">
                  <font color="#a31515" face="Consolas" size="2">&quot;Cannot update value&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">);</font></font></font></font></font></p>
<ul>
   <li>
      <font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">int</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> DeleteById(</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">object</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> primaryKey, </font></font>
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">GenericRepositoryParmeter</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> param = </font></font>
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">
            <font color="#0000ff" face="Consolas" size="2">null</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">); =&gt; delete an entity find by its primary keys, ONLY if the entity match with &quot;FilterContextDelete&quot; :</font></font></li>
</ul>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">int</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> id = 1;<br/><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">int</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> ret = Repository.DeleteById(<font face="Consolas" size="2">id</font>);<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">System.Diagnostics.</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Debug</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Assert(ret == 0, </font></font>
                                 <font color="#a31515" face="Consolas" size="2">
                                    <font color="#a31515" face="Consolas" size="2">
                                       <font color="#a31515" face="Consolas" size="2">&quot;Cannot delete value&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">);</font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>&#160;</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">=&gt; Begin insert id at a specific value</font></font></p>
<p>
   <font face="Consolas" size="2">If the key of your entity is not in automatic increment, the id will be generated based on the min value in the liste +1. You can use the option 
      <font face="Consolas" size="2">
         <font face="Consolas" size="2">MinInsertKeysValue to begin at a specific number:</font></font></font></p>
<p>&#160;<font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> entity = </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
   <font color="#2b91af" face="Consolas" size="2">
      <font color="#2b91af" face="Consolas" size="2">
         <font color="#2b91af" face="Consolas" size="2">MyEntity</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">();<br/><font face="Consolas" size="2"><font face="Consolas" size="2">entity.Name = &quot;MyName&quot;;<br/><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">Repository.<font face="Consolas" size="2"><font face="Consolas" size="2">MinInsertKeysValue = 10000;<font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><br/><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">MyEntity</font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>entityInsered = Repository.Insert(entity);</font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>&#160;</p>
<p>
   <font face="Consolas" size="2"></font>&#160;</p>
<p>
   <font face="Consolas" size="2">- 
      <font face="Consolas" size="2">
         <font face="Consolas" size="2">ListInclude</font></font></font></p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2"><font face="Consolas" size="2">- 
                  <font color="#2b91af" face="Consolas" size="2">
                     <font color="#2b91af" face="Consolas" size="2">
                        <font color="#2b91af" face="Consolas" size="2">GenericRepositoryParmeter</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> param</font></font><br/>&#160;</font></font></font></font></font></p>
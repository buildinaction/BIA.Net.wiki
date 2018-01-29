<a name="Sources"></a> 
<h1>Where to find the dialog sources and how to use it ?</h1>
<p>To use the dialog components, the packages BIA.Net.Dialog and BIA.Net.Dialog.MVC have to be installed in the project. Once it is done, a folder BIA.Net is added to the &quot;Scripts&quot; folder. This folder contains a javascript file called &quot;Dialog.js&quot;.&#160;Most of the code concerning the dialog is in this file.</p>
<p>The same goes in the &quot;Content&quot; folder with Dialog.css which contains the styles applied to the dialog.</p>
<p>Before using BIA.Net.Dialog packages, make sure that the dialog.js is added in App_Start\BundleConfig.cs in functionRegisterBundles : </p>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font face="Consolas" size="2"><font face="Consolas" size="2">            bundleProjectJs.IncludeDirectory(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Scripts/BIA.Net&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;*.js&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">true</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">);</font></font></p>
</blockquote>
<font face="Consolas" size="2"> 
   <font face="Consolas" size="2">
      <blockquote dir="ltr" style="margin-right: 0px;">
         <p>bundles.Add(bundleProjectJs);</p>
      </blockquote>
      <p>
         <span class="ms-rteThemeFontFace-1" style="font-size: 13px;">The same goes for the &quot;~/Content/themes/base/css&quot; bundle :</span></p>
      <blockquote dir="ltr" style="margin-right: 0px;">
         <p>
            <font face="Consolas" size="2"> 
               <font face="Consolas" size="2">            bundles.Add(</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">StyleBundle</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">).Include(</font></font></p>
         <font face="Consolas" size="2"> 
            <font face="Consolas" size="2"> </font></font>
         <p>
            <font face="Consolas" size="2"><font face="Consolas" size="2">                      </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/jquery-ui.min.css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">,</font></font></p>
         <font face="Consolas" size="2"> 
            <font face="Consolas" size="2"> </font></font>
         <p>
            <font face="Consolas" size="2"><font face="Consolas" size="2">                      </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/core.css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">,</font></font></p>
         <font face="Consolas" size="2"> 
            <font face="Consolas" size="2"> </font></font>
         <p>
            <font face="Consolas" size="2"><font face="Consolas" size="2">                      </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/dialog.css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">,</font></font></p>
         <font face="Consolas" size="2"> 
            <font face="Consolas" size="2"> </font></font>
         <p>
            <font face="Consolas" size="2"><font face="Consolas" size="2">                      </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/theme.css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">,</font></font></p>
         <font face="Consolas" size="2"> 
            <font face="Consolas" size="2"> </font></font>
         <p>
            <font face="Consolas" size="2"><font face="Consolas" size="2">                      </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/BIA.Net/Dialog.css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">));</font></font></p>
      </blockquote>
      <p>
         <span class="ms-rteThemeFontFace-1" style="font-size: 13px;">&#160;Then, make sure that these bundles are used in &quot;Views/Shared/_SafranLayout.cshtml :</span></p>
      <blockquote dir="ltr" style="margin-right: 0px;">
         <p>
            <span class="ms-rteThemeFontFace-1" style="font-size: 13px;"> 
               <font face="Consolas" size="2"> 
                  <font face="Consolas" size="2">    @</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Scripts</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Render(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/bundles/ProjectJs&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font></span></p>
         <p>
            <span class="ms-rteThemeFontFace-1" style="font-size: 13px;"> 
               <font face="Consolas" size="2"> 
                  <font face="Consolas" size="2"> 
                     <font face="Consolas" size="2">    @</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">Styles</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Render(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;~/Content/themes/base/css&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font></font></span></p>
      </blockquote>
      <p>
         <span class="ms-rteThemeFontFace-1" style="font-size: 13px;"> 
            <font face="Consolas" size="2"></font></span>&#160;</p></font></font><a name="Transform"></a> 
<h1>Transform MVC page into dialog</h1>
<p>&#160;To transform a MVC page into a dialog, the only thing to do is to add the HtmlAttribute&#160; 
   <font face="Consolas" size="2">BIADialogLink = </font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Type:Modal&quot;&#160; 
            <span class="ms-rteThemeFontFace-1 ms-rteThemeForeColor-2-5" style="font-size: 13px;">in a link. As an example, the following line :</span></font></font></font></p>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font face="Consolas" size="2"> 
         <font face="Consolas" size="2"> @Html.ActionLink(<strong class="ms-rteForeColor-2"><em>[TextOfTheLink]</em></strong></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, 
            <strong class="ms-rteForeColor-2"><em>[NameOfTheView]</em></strong></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { id=item.Id }, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { BIADialogLink = </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Type:Modal&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> })</font></font></p>
</blockquote>
<p>
   <font class="ms-rteThemeFontFace-1" face="Consolas" size="2" style="font-size: 13px;">Be careful, in an&#160;ActionLink, HtmlAttributes is the fourth&#160;element </font>&#160;to complete. If there is no data to send, do as following :</p>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font face="Consolas" size="2"> 
         <font face="Consolas" size="2">    @Html.ActionLink(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><strong class="ms-rteForeColor-2"><em><font face="Consolas" size="2">[TextOfTheLink]</font></em></strong><font face="Consolas" size="2"><font face="Consolas" size="2"><span class="ms-rteThemeForeColor-2-5">,</span><strong class="ms-rteForeColor-2"><em>[NameOfTheView]</em></strong></font></font></font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { }, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { BIADialogLink = </font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Type:Modal&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> })</font></font></p>
</blockquote>
<p dir="ltr">
   <font class="ms-rteThemeFontFace-1" style="font-size: 13px;">By doing so, your MVC page will open in a dialog only if the Controller of the page you want to be opened in a dialog inherit from DialogBaseController (or inherit from a controller that inherits from DialogBaseController).</font></p>
<p dir="ltr">
   <font class="ms-rteThemeFontFace-1" style="font-size: 13px;"></font>&#160;</p> 
<a name="Refresh"></a> 
<h1>Refresh a view when using dialog</h1>
<p>&#160;When using a dialog that impacts some data on the view that displays this data, it may be needed to refresh this specified view in order to display the impacted data.</p>
<p>To do so, take the part of your html code you want to be refreshed and put it in a partial view with the same Model as the view it is taken from. Then, in your view,&#160;encapsulate your partial view in a div with the following HtmlAttributes :</p>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font color="#0000ff" face="Consolas" size="2"> 
         <font color="#0000ff" face="Consolas" size="2"> 
            <font color="#0000ff" face="Consolas" size="2">&lt;</font></font></font><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2">div</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2">BIADialogRefresh</font></font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">=&quot;Url:</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">@Url.Action(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;_List&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">;OnFormValidated:</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">@Url.Action(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Create&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">|</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">@Url.Action(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Edit&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">|</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">@Url.Action(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;Delete&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">)</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2">style</font></font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">=&quot;</font></font></font><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2">overflow</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">: </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">auto</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">;</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&quot;&gt;</font></font></font></p>
   <font color="#0000ff" face="Consolas" size="2"> 
      <font color="#0000ff" face="Consolas" size="2"> 
         <font color="#0000ff" face="Consolas" size="2"> </font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"></font></font>
   <blockquote dir="ltr" style="margin-right: 0px;">
      <p>
         <font face="Consolas" size="2"><font face="Consolas" size="2">    @Html.Partial(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&quot;_List&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, Model)</font></font></p>
   </blockquote>
   <font face="Consolas" size="2"> 
      <font face="Consolas" size="2"> </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"></font></font></font>
   <p>
      <font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&lt;/</font></font></font><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2">div</font></font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&gt;</font></font></font></p>
</blockquote>
<p>&#160;In the example above, &quot;_List&quot; is the name of the action that returns the partial view and &quot;Create&quot;, &quot;Edit&quot;, &quot;Delete&quot; are the names of the actions that trigger the refresh of the partial view.</p>
<p>&#160;</p> 
<a name="JS"></a> 
<h1>Call&#160;javascript events linked to a dialog</h1>
<p>&#160;The dialog component allows the trigger of events linked to a dialog lifecycle. To do so, you will have to add the following code into the &quot;Scripts&quot; section of a page :</p>
<font face="Consolas" size="2"> 
   <font face="Consolas" size="2">
      <p>@section Scripts {</p> </font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font face="Consolas" size="2"><font face="Consolas" size="2">    </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&lt;</font></font></font><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2">script</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2"><font color="#ff0000" face="Consolas" size="2">type</font></font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">=&quot;text/javascript&quot;&gt;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">&#160;&#160;&#160;&#160;&#160;&#160;</font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font></p>
   <blockquote dir="ltr" style="margin-right: 0px;">
      <p>
         <font face="Consolas" size="2"><font face="Consolas" size="2">        $(window).on(</font></font><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2"><font color="#a31515" face="Consolas" size="2">&#39;<strong class="ms-rteForeColor-2"><em>[NameOfTheEvent]</em></strong>&#39;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">function</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> (e) {</font></font></p>
      <font face="Consolas" size="2"> 
         <font face="Consolas" size="2"> </font></font></blockquote>
</blockquote>
<font face="Consolas" size="2"><font face="Consolas" size="2">
      <blockquote dir="ltr" style="margin-right: 0px;">
         <blockquote dir="ltr" style="margin-right: 0px;">
            <blockquote dir="ltr" style="margin-right: 0px;">
               <p dir="ltr" style="margin-right: 0px;">
                  <strong>Put here the code of your action</strong></p>
            </blockquote>
         </blockquote>
      </blockquote>
      <blockquote dir="ltr" style="margin-right: 0px;">
         <blockquote dir="ltr" style="margin-right: 0px;">
            <p dir="ltr">        });</p>
         </blockquote>
      </blockquote></font></font>
<blockquote dir="ltr" style="margin-right: 0px;">
   <p>
      <font face="Consolas" size="2"><font face="Consolas" size="2">    </font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&lt;/</font></font></font><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2"><font color="#800000" face="Consolas" size="2">script</font></font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">&gt;</font></font></font></p>
</blockquote>
<font color="#0000ff" face="Consolas" size="2"> 
   <font color="#0000ff" face="Consolas" size="2"> 
      <font color="#0000ff" face="Consolas" size="2"> </font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">
      <p>}</p></font></font>
<p>&#160;Here is the list of the events that can be triggered :</p>
<ul>
   <li>
      <strong>OnBIADialogLoaded</strong> : Event triggered when the dialog is opened or when another page is loaded in the dialog</li>
   <li>
      <strong>OnBIADialogResize</strong> : Event triggered when the dialog is resized</li>
   <li>
      <strong>OnBIADialogRefreshing </strong>: Event triggered before the refresh of a view using the BIADialogRefresh attribute</li>
   <li>
      <strong>OnBIADialogRefreshed</strong>&#160;: Event triggered after the refresh of a view using the BIADialogRefresh attribute</li>
</ul> 
<a name="Advanced"></a> 
<h1>Advanced parameters when using dialog</h1>
<p>&#160;When using the dialog component to open a page in a dialog, several parameters can be added in the BIADialogLink HtmlAttribute:</p>
<ul>
   <li>
      <em>Height </em>: Define the height of the dialog in pixel. By default it is 3/4 of the parent page height.</li>
   <li>
      <em>Width </em>: Define the&#160;width of the dialog in pixel. By default it is 3/4 of the parent page width.</li>
   <li>
      <em>MinHeight </em>: Define the minimal height of the dialog in pixel. By default it is&#160;300px.</li>
   <li>
      <em>MinWidth </em>: Define the&#160;minimal width&#160;of the dialog in pixel. By default it is&#160;300px.</li>
   <li>
      <em>Ratio </em>: Define the ratio in height and width of the dialog comparing to the parent page. By default it is 3/4.</li>
   <li>
      <em>RatioHeight </em>: Define the ratio in height of the dialog comparing to the parent page. By default it is 3/4.</li>
   <li>
      <em>RatioWidth </em>: Define the ratio in&#160;width of the dialog comparing to the parent page. By default it is 3/4.</li>
   <li>
      <em>Type </em>: The type of a dialog can be &quot;Modal&quot; or &quot;Non-Modal&quot;. Use non-modal to give the user the possibility of opening several dialog at the same time.</li>
   <li>
      <em>Id</em> : Give the dialog an identifier. This parameter is used to close a specific dialog when an other&#160;dialog with the same id and the same parent is opened. Use it especially for several Non-Modal dialog that display the same piece of data.</li>
</ul>
<p>Example of use in Views/<strong class="ms-rteForeColor-2"><em>[YourGeneratedItems]</em></strong>/_List.cshtml :</p>
<p>
   <font face="Consolas" size="2"><font face="Consolas" size="2">                @Html.ActionLink(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TextResources</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Edit, </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Edit&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { id = item.Id }, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { BIADialogLink = </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Type:Non-Modal;Id:IdName&quot; 
            <span class="ms-rteThemeForeColor-2-5">+ @item.Id + </span>&quot;;Ratio:0.5&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> }) |</font></font></p>
<font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
<p>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">                @Html.ActionLink(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TextResources</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Details, </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Details&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { id = item.Id }, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { BIADialogLink = </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Type:Non-Modal;<font face="Consolas"><font color="#a31515" size="2">Id:IdName&quot; </font>
               <span class="ms-rteThemeForeColor-2-5">
                  <font size="2">+ @item.Id + </font></span>
               <font color="#a31515" size="2">&quot;;</font></font>Ratio:0.5&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> }) |</font></font></p>
<font face="Consolas" size="2"><font face="Consolas" size="2"> </font></font>
<p>
   <font face="Consolas" size="2">
      <font face="Consolas" size="2">                @Html.ActionLink(</font></font><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2"><font color="#2b91af" face="Consolas" size="2">TextResources</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Delete, </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Delete&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { id = item.Id }, </font></font>
   <font color="#0000ff" face="Consolas" size="2">
      <font color="#0000ff" face="Consolas" size="2">
         <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { BIADialogLink = </font></font>
   <font color="#a31515" face="Consolas" size="2">
      <font color="#a31515" face="Consolas" size="2">
         <font color="#a31515" face="Consolas" size="2">&quot;Type:Non-Modal;<font face="Consolas"><font color="#a31515" size="2">Id:IdName&quot; </font>
               <span class="ms-rteThemeForeColor-2-5">
                  <font size="2">+ @item.Id + </font></span>
               <font color="#a31515" size="2">&quot;;</font></font>Ratio:0.5&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> })</font></font></p>
<p>&#160;</p>
<font class="ms-rteThemeFontFace-1" style="font-size: 13px;">
   <p>Known problems :</p> 
   <p>Be careful on javascript that submits form: </p> 
   <blockquote dir="ltr" style="margin-right: 0px;">
      <p>Sometime after the submit there is another submit or redirect, in a standard form you won&#39;t see it because the current page change and cancel this second action :</p>
   </blockquote> 
   <blockquote dir="ltr" style="margin-right: 0px;">
      <p>
         <span style="font-size: 11px;">                
            <font color="#0000ff" face="Consolas">
               <font color="#0000ff" face="Consolas">
                  <font color="#0000ff" face="Consolas">&lt;</font></font></font><font color="#800000" face="Consolas"><font color="#800000" face="Consolas"><font color="#800000" face="Consolas">button</font></font></font><font face="Consolas"><font face="Consolas"> </font></font>
            <font color="#ff0000" face="Consolas">
               <font color="#ff0000" face="Consolas">
                  <font color="#ff0000" face="Consolas">onclick</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">=&quot;</font></font></font><font face="Consolas"><font face="Consolas">$(</font></font><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas">&#39;#myForm-Create-Item&#39;</font></font></font><font face="Consolas"><font face="Consolas">).append(</font></font><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas">&#39;&lt;input type=\&#39;hidden\&#39; name=\&#39;Action\&#39; value=\&#39;Apply\&#39; /&gt;&#39;</font></font></font><font face="Consolas"><font face="Consolas">).submitNoValidation();</font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&quot;</font></font></font><font face="Consolas"><font face="Consolas"> </font></font>
            <font color="#ff0000" face="Consolas">
               <font color="#ff0000" face="Consolas">
                  <font color="#ff0000" face="Consolas">class</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">=&quot;btn btn-1 btn-lg&quot;&gt;</font></font></font><font face="Consolas"><font face="Consolas">Apply it</font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&lt;/</font></font></font><font color="#800000" face="Consolas"><font color="#800000" face="Consolas"><font color="#800000" face="Consolas">button</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&gt;</font></font></font></span></p> 
      <p>				=&gt; you should add (type=&quot;button&quot;) to not resubmit the form after the onClick action.</p> 
      <p>
         <span style="font-size: 11px;">                
            <font color="#0000ff" face="Consolas">
               <font color="#0000ff" face="Consolas">
                  <font color="#0000ff" face="Consolas">&lt;</font></font></font><font color="#800000" face="Consolas"><font color="#800000" face="Consolas"><font color="#800000" face="Consolas">button</font></font></font><font face="Consolas"><font face="Consolas"> </font></font>
            <font color="#ff0000" face="Consolas">
               <font color="#ff0000" face="Consolas">
                  <font color="#ff0000" face="Consolas">type</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">=&quot;button&quot;</font></font></font><font face="Consolas"><font face="Consolas"> </font></font>
            <font color="#ff0000" face="Consolas">
               <font color="#ff0000" face="Consolas">
                  <font color="#ff0000" face="Consolas">onclick</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">=&quot;</font></font></font><font face="Consolas"><font face="Consolas">$(</font></font><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas">&#39;#myForm-Create-Item&#39;</font></font></font><font face="Consolas"><font face="Consolas">).append(</font></font><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas"><font color="#a31515" face="Consolas">&#39;&lt;input type=\&#39;hidden\&#39; name=\&#39;Action\&#39; value=\&#39;Apply\&#39; /&gt;&#39;</font></font></font><font face="Consolas"><font face="Consolas">).submitNoValidation();</font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&quot;</font></font></font><font face="Consolas"><font face="Consolas"> </font></font>
            <font color="#ff0000" face="Consolas">
               <font color="#ff0000" face="Consolas">
                  <font color="#ff0000" face="Consolas">class</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">=&quot;btn btn-1 btn-lg&quot;&gt;</font></font></font><font face="Consolas"><font face="Consolas">Apply it</font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&lt;/</font></font></font><font color="#800000" face="Consolas"><font color="#800000" face="Consolas"><font color="#800000" face="Consolas">button</font></font></font><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas"><font color="#0000ff" face="Consolas">&gt;</font></font></font></span></p>
   </blockquote> 
   <p>Warning if you have several forms in page and dialog you can mismatch the form to submit if you call it by the id. Be sure to use an unique id for forms in all your application.</p> 
   <p>We suggest you to add the action name and controller name in the form id : </p> 
   <blockquote dir="ltr" style="margin-right: 0px;">
      <p>				
         <font face="Consolas" size="2"><font face="Consolas" size="2">@</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">using</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> (Html.BeginForm(</font></font><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2"><font color="#0000ff" face="Consolas" size="2">null</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
         <font color="#0000ff" face="Consolas" size="2">
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">null</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, </font></font>
         <font color="#2b91af" face="Consolas" size="2">
            <font color="#2b91af" face="Consolas" size="2">
               <font color="#2b91af" face="Consolas" size="2">FormMethod</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">.Post, </font></font>
         <font color="#0000ff" face="Consolas" size="2">
            <font color="#0000ff" face="Consolas" size="2">
               <font color="#0000ff" face="Consolas" size="2">new</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> { id = </font></font>
         <font color="#a31515" face="Consolas" size="2">
            <font color="#a31515" face="Consolas" size="2">
               <font color="#a31515" face="Consolas" size="2">&quot;myForm-Create-Item&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2">, @class = </font></font>
         <font color="#a31515" face="Consolas" size="2">
            <font color="#a31515" face="Consolas" size="2">
               <font color="#a31515" face="Consolas" size="2">&quot;PreventDuplicateRequest&quot;</font></font></font><font face="Consolas" size="2"><font face="Consolas" size="2"> }))</font></font></p>
   </blockquote></font>
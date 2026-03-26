<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>learning objective: learning how to use templates and for_each statements to write reusable and scalable GeoDMS configurations</em></p>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">introduction</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">As GeoDMS configurations grow in size and complexity, repeating the same model logic for multiple scenarios, datasets or time periods quickly becomes tedious and error-prone. Meta scripting addresses this by providing two powerful mechanisms:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Templates</strong>: define reusable model logic once and instantiate it multiple times with different inputs.</li>
<li class="whitespace-normal break-words pl-2"><strong>for_each / for_each_ind</strong>: generate a set of tree items dynamically, based on the contents of a data item.</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Together, these concepts bring a level of abstraction to GeoDMS scripting comparable to functions and loops in a general-purpose programming language. They are essential for writing clean, maintainable models and for scenario analyses where the same calculations need to be applied across many variants.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>Reading tip: for background on tree items, expressions and namespaces, see <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-1,-Learning-the-basic-concepts-of-GeoDMS">Module 1</a></em></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">templates</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">what is a template?</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">In GeoDMS, a <strong>template</strong> is a container of calculation rules (model logic) that includes at least one <strong>case parameter</strong> — an input whose value is not yet known at definition time. A template can be compared to a function in a programming language: the logic is defined once, and you call it with different arguments to produce different results.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The formal definitions:</p>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>A template is defined as a set of calculation rules (model logic) with at least one case parameter.</em></p>
</blockquote>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>A case is defined as an instantiated template with values set for each case parameter.</em></p>
</blockquote>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">how to define a template</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">A template is defined using the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Template</code> keyword followed by the template name and a set of subitems enclosed in curly braces:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template MyTemplate
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  attribute&lt;float32&gt; input_attribute (domain);
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;float32&gt; result (domain) := input_attribute * 2.0;
</span><span>}</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Key points:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">The <strong>case parameters</strong> are configured as the <strong>first subitems</strong> of the template, before any model logic.</li>
<li class="whitespace-normal break-words pl-2">It is good practice to mark the beginning and end of the case parameters with comments, as shown above.</li>
<li class="whitespace-normal break-words pl-2">Case parameters are not explicitly marked in the syntax; the convention of using comments makes the configuration much easier to read and maintain.</li>
<li class="whitespace-normal break-words pl-2">Do not use existing GeoDMS <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://geodms.nl/docs/operators-and-functions.html">function names</a> as template names.</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>Reading tip: for more information on case parameters, see the page: <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://geodms.nl/docs/case-parameter.html">case parameter</a></em></p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">default values for case parameters</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">A case parameter can optionally be given a default value via an expression or primary data:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template MyTemplate
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  attribute&lt;float32&gt; input_attribute (domain) := const(0.0, domain);
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;float32&gt; result (domain) := input_attribute * 2.0;
</span><span>}</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">If a default is set, the template can be instantiated without specifying a value for that parameter, and the default will be used. Values supplied at instantiation always override the defaults.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">case instantiation</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">To use a template, you create a <strong>case instantiation</strong>: a container whose expression calls the template name and provides values for each case parameter.</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container Cases
</span></span><span>{
</span><span>  container scenario_A := MyTemplate(data/scenario_A_values);
</span><span>  container scenario_B := MyTemplate(data/scenario_B_values);
</span><span>  container scenario_C := MyTemplate(data/scenario_C_values);
</span><span>}</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Each instantiation creates a separate subtree with all the items defined in the template, but calculated using the supplied case parameter values. This makes it straightforward to compare results across scenarios within the GeoDMS GUI.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>Reading tip: for more information, see the page: <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://geodms.nl/docs/case-instantiation.html">case instantiation</a></em></p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">a practical template example</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The following example defines a template that calculates accessibility scores for a given set of facilities, then aggregates the results to multiple spatial levels:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template CalcAccessibility
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  attribute&lt;meter&gt;  dist_to_facility (residential/vbo);
</span><span>  parameter&lt;string&gt; facility_label;
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;meter&gt;  dist_clipped (residential/vbo) := min_elem(dist_to_facility, 5000[meter]);
</span><span>
</span><span>  container by_neighbourhood := AggregateToNeighbourhood(dist_clipped);
</span><span>  container by_municipality  := AggregateToMunicipality(dist_clipped);
</span><span>}
</span><span>
</span><span>container Accessibility
</span><span>{
</span><span>  container supermarket    := CalcAccessibility(distances/supermarket,    'Supermarket');
</span><span>  container general_pract  := CalcAccessibility(distances/general_pract,  'GP');
</span><span>  container primary_school := CalcAccessibility(distances/primary_school, 'Primary school');
</span><span>}</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Because all three cases use the same template, a change to the model logic (e.g. changing the clipping distance) only needs to be made in one place.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">nesting templates</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Templates can call other templates. This allows you to build up a hierarchy of reusable components:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template AggregateToNeighbourhood
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  attribute&lt;meter&gt; dist_values (residential/vbo);
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;meter&gt; mean_dist (neighbourhoods) := mean(dist_values, residential/neighbourhood_rel);
</span><span>}</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The template <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">CalcAccessibility</code> in the example above calls <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">AggregateToNeighbourhood</code> and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">AggregateToMunicipality</code>, which are themselves templates. This nested structure is a common pattern in larger GeoDMS models.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">for_each and for_each_ind</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">what is for_each?</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Where templates allow you to instantiate the same logic for a manually specified set of cases, <strong>for_each</strong> goes one step further: it generates a set of tree items automatically, based on the values occurring in a data item of a domain unit.</p>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>The for_each group represents a family of functions used to generate a set of items for each element of a domain unit.</em></p>
</blockquote>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This is the GeoDMS equivalent of a loop: instead of writing out <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">container year_2000 := ...</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">container year_2010 := ...</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">container year_2020 := ...</code> by hand, you define the logic once and let for_each create the containers for each element in a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">years</code> domain unit.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">for_each_ind: the modern variant</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Since GeoDMS version 7.163, the original <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each</code> family of functions is gradually being replaced by the more flexible <strong><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code></strong> function. The suffix <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">_ind</code> stands for <em>indirect</em>: the function's options are passed as a string in the first argument, rather than being encoded in the function name itself.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">It is recommended to use <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> in new configurations. The older <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_*</code> variants are still supported for backwards compatibility.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">syntax</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>for_each (legacy)</strong>:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container result := for_each_&lt;options&gt;(name_attribute, ...other arguments...);</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>for_each_ind (recommended)</strong>:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container result := for_each_ind('&lt;options&gt;', name_attribute, ...other arguments...);</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">options</code> string controls which arguments the function expects. The possible option characters are:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Character | Meaning
-- | --
n | name for each new item (always required, and always first)
e | expression for each new item
t | template to be instantiated for each new item
d[n] | domain unit; optional n if units come from a named container
v[n] | values unit; optional n if units come from a named container
l | label property
d | description property
a[t] | storagename; optional t for storage type
s | sqlstring property
c | cdf property
u | url property

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The result is a container <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">regions</code> with a parameter for each province, named after the province, containing the number of inhabitants.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Note the indirect expression syntax: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">'Relational/Region/NrInhabitants[rel]'</code> is a <em>string</em> that GeoDMS evaluates in the context of each generated item. The placeholder <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">[rel]</code> refers to the index of the current element in the domain unit.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>Reading tip: for more information on indirect expressions, see the page: <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://geodms.nl/docs/indirect-expression.html">indirect expression</a></em></p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">example 2: reading files dynamically</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Generate an attribute for each factor by reading a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.tif</code> file per factor:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container FactorData := for_each_ind(
</span></span><span>     'ndvnda'                                          // options: name, domain, values (named container), description, storagename
</span><span>    ,MetaData/Factors/Name                             // name attribute
</span><span>    ,Geography/Albers1kmGrid                           // domain unit
</span><span>    ,Units                                             // container where values units are found
</span><span>    ,MetaData/Factors/ValuesUnit                       // values unit (looked up in Units container)
</span><span>    ,MetaData/Factors/Descr                            // description
</span><span>    ,'%sourceDataProjDir%/' + FileName + '.tif'        // storage name
</span><span>);</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This is a common pattern when working with a large collection of raster files that share the same spatial domain but have different value types. The metadata (names, units, file paths) is stored in a small lookup table, and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> generates the reading configuration automatically.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">example 3: using a template with for_each_ind</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">When the generated items need subitems of their own, a <strong>template</strong> is used instead of an expression. The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">t</code> option triggers this:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template YearTemplate
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  parameter&lt;string&gt; year_name;
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;uint32&gt; population (grid) :=
</span><span>      read(gridDomain, '%SourceDataDir%/pop/' + year_name + '.tif', gdal.grid);
</span><span>
</span><span>  attribute&lt;uint32&gt; pop_per_municipality (municipalities) :=
</span><span>      sum(population, grid/municipality_rel);
</span><span>}
</span><span>
</span><span>container PopulationByYear := for_each_ind(
</span><span>     'nt'                   // options: name, template
</span><span>    ,period/Name            // name attribute (e.g. '2000', '2010', '2020', '2030')
</span><span>    ,YearTemplate           // template to instantiate
</span><span>);</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The result is a container <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">PopulationByYear</code> with a subcontainer for each year, each containing a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">population</code> grid and a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pop_per_municipality</code> attribute.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">example 4: reading shapefiles per category</h3>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container Read_Shapefiles := for_each_ind(
</span></span><span>     'nxat'
</span><span>    ,Classifications/Services/name
</span><span>    ,uint32
</span><span>    ,'%ProjDir%/Data/src/' + Services/name + '_selection.shp'
</span><span>    ,'gdal.vect'
</span><span>);</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Here <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">x</code> specifies the value type directly (rather than looking it up from a container), and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">at</code> sets both the storage name and the storage type.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">be aware: performance</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The evaluation of a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> (and its predecessors) is triggered when the GeoDMS GUI generates the meta/scheme information for the tree — i.e. when you expand items in the tree view. If the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">name</code> argument or any other argument depends on reading large primary data files or performing complex calculations, this can make the tree view slow to expand.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Advice</strong>: keep the arguments to <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> as lightweight as possible. Use small metadata tables (e.g. a simple list of names stored as a parameter or in a small FSS file) rather than deriving names from large datasets.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">asitemname</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The attribute used as the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">name</code> argument must contain values that are valid as GeoDMS item names (alphanumeric and underscores only, not starting with a digit). If your names contain spaces or other special characters, use the <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://geodms.nl/docs/asitemname.html"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">asitemname</code></a> function to convert them:</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>container results := for_each_ind(
</span></span><span>     'ne'
</span><span>    ,asitemname(MyDomain/RawNames)
</span><span>    ,'some_expression[rel]'
</span><span>);</span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">combining templates and for_each_ind</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Templates and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> are most powerful when combined. A common pattern in real-world GeoDMS models is:</p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Define a template that captures the full analysis for one scenario or dataset.</li>
<li class="whitespace-normal break-words pl-2">Use <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> to instantiate that template for each element of a scenario domain unit.</li>
</ol>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Template ScenarioAnalysis
</span></span><span>{
</span><span>  // begin case parameters
</span><span>  parameter&lt;string&gt; scenario_name;
</span><span>  // end case parameters
</span><span>
</span><span>  attribute&lt;float32&gt; suitability (grid) :=
</span><span>      read(gridDomain, '%ProjDir%/suitability/' + scenario_name + '.tif', gdal.grid);
</span><span>
</span><span>  attribute&lt;float32&gt; mean_suitability_per_region (regions) :=
</span><span>      mean(suitability, grid/region_rel);
</span><span>}
</span><span>
</span><span>container Scenarios := for_each_ind(
</span><span>     'nt'
</span><span>    ,ScenarioList/name
</span><span>    ,ScenarioAnalysis
</span><span>);</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This approach scales gracefully: adding a new scenario requires only adding a row to <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ScenarioList</code>, with no changes to the analysis logic.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">try it yourself!</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">In this exercise, you will apply templates and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> to refactor a configuration that repeats the same analysis logic for multiple land-use types.</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Download the project <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip">here</a> and unzip to a folder like <em>C:/prj/GeoDMSAcademy</em>.</li>
<li class="whitespace-normal break-words pl-2">Open the file <em>exercise.dms</em> in the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GeoDMS_Academy\meta_scripting\cfg</code> subfolder with the GeoDMS GUI.</li>
<li class="whitespace-normal break-words pl-2">The configuration currently contains three separate containers — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">residential</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">commercial</code> and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">industrial</code> — each with an identical set of calculations applied to different input data. The code works correctly but is highly repetitive.</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">We ask you to refactor the configuration by:</p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Defining a template that captures the shared calculation logic. Which items are the case parameters?</li>
<li class="whitespace-normal break-words pl-2">Replacing the three containers with three case instantiations of your new template.</li>
<li class="whitespace-normal break-words pl-2"><strong>(Advanced)</strong> Add a metadata table <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">LandUseTypes</code> with the names and file paths for each land-use type, and use <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">for_each_ind</code> to generate the three cases automatically.</li>
</ol>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Check your result against the <em>result.dms</em> file in the same subfolder.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Go to <strong>previous</strong> module: <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-2,-Loading-and-storing-data-sources">Module 2, Loading and storing data sources</a></p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Go to <strong>next</strong> module: <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-3,-Basic-analyses-with-vector-data">Module 3, Basic analyses with vector data</a></p><!--EndFragment-->
</body>
</html>learning objective: learning how to use templates and for_each statements to write reusable and scalable GeoDMS configurations
introduction
As GeoDMS configurations grow in size and complexity, repeating the same model logic for multiple scenarios, datasets or time periods quickly becomes tedious and error-prone. Meta scripting addresses this by providing two powerful mechanisms:

Templates: define reusable model logic once and instantiate it multiple times with different inputs.
for_each / for_each_ind: generate a set of tree items dynamically, based on the contents of a data item.

Together, these concepts bring a level of abstraction to GeoDMS scripting comparable to functions and loops in a general-purpose programming language. They are essential for writing clean, maintainable models and for scenario analyses where the same calculations need to be applied across many variants.
Reading tip: for background on tree items, expressions and namespaces, see [Module 1](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-1,-Learning-the-basic-concepts-of-GeoDMS)

templates
what is a template?
In GeoDMS, a template is a container of calculation rules (model logic) that includes at least one case parameter — an input whose value is not yet known at definition time. A template can be compared to a function in a programming language: the logic is defined once, and you call it with different arguments to produce different results.
The formal definitions:

A template is defined as a set of calculation rules (model logic) with at least one case parameter.


A case is defined as an instantiated template with values set for each case parameter.

how to define a template
A template is defined using the Template keyword followed by the template name and a set of subitems enclosed in curly braces:
Template MyTemplate
{
  // begin case parameters
  attribute<float32> input_attribute (domain);
  // end case parameters

  attribute<float32> result (domain) := input_attribute * 2.0;
}
Key points:

The case parameters are configured as the first subitems of the template, before any model logic.
It is good practice to mark the beginning and end of the case parameters with comments, as shown above.
Case parameters are not explicitly marked in the syntax; the convention of using comments makes the configuration much easier to read and maintain.
Do not use existing GeoDMS [function names](https://geodms.nl/docs/operators-and-functions.html) as template names.

Reading tip: for more information on case parameters, see the page: [case parameter](https://geodms.nl/docs/case-parameter.html)
default values for case parameters
A case parameter can optionally be given a default value via an expression or primary data:
Template MyTemplate
{
  // begin case parameters
  attribute<float32> input_attribute (domain) := const(0.0, domain);
  // end case parameters

  attribute<float32> result (domain) := input_attribute * 2.0;
}
If a default is set, the template can be instantiated without specifying a value for that parameter, and the default will be used. Values supplied at instantiation always override the defaults.
case instantiation
To use a template, you create a case instantiation: a container whose expression calls the template name and provides values for each case parameter.
container Cases
{
  container scenario_A := MyTemplate(data/scenario_A_values);
  container scenario_B := MyTemplate(data/scenario_B_values);
  container scenario_C := MyTemplate(data/scenario_C_values);
}
Each instantiation creates a separate subtree with all the items defined in the template, but calculated using the supplied case parameter values. This makes it straightforward to compare results across scenarios within the GeoDMS GUI.
Reading tip: for more information, see the page: [case instantiation](https://geodms.nl/docs/case-instantiation.html)
a practical template example
The following example defines a template that calculates accessibility scores for a given set of facilities, then aggregates the results to multiple spatial levels:
Template CalcAccessibility
{
  // begin case parameters
  attribute<meter>  dist_to_facility (residential/vbo);
  parameter<string> facility_label;
  // end case parameters

  attribute<meter>  dist_clipped (residential/vbo) := min_elem(dist_to_facility, 5000[meter]);

  container by_neighbourhood := AggregateToNeighbourhood(dist_clipped);
  container by_municipality  := AggregateToMunicipality(dist_clipped);
}

container Accessibility
{
  container supermarket    := CalcAccessibility(distances/supermarket,    'Supermarket');
  container general_pract  := CalcAccessibility(distances/general_pract,  'GP');
  container primary_school := CalcAccessibility(distances/primary_school, 'Primary school');
}
Because all three cases use the same template, a change to the model logic (e.g. changing the clipping distance) only needs to be made in one place.
nesting templates
Templates can call other templates. This allows you to build up a hierarchy of reusable components:
Template AggregateToNeighbourhood
{
  // begin case parameters
  attribute<meter> dist_values (residential/vbo);
  // end case parameters

  attribute<meter> mean_dist (neighbourhoods) := mean(dist_values, residential/neighbourhood_rel);
}
The template CalcAccessibility in the example above calls AggregateToNeighbourhood and AggregateToMunicipality, which are themselves templates. This nested structure is a common pattern in larger GeoDMS models.

for_each and for_each_ind
what is for_each?
Where templates allow you to instantiate the same logic for a manually specified set of cases, for_each goes one step further: it generates a set of tree items automatically, based on the values occurring in a data item of a domain unit.

The for_each group represents a family of functions used to generate a set of items for each element of a domain unit.

This is the GeoDMS equivalent of a loop: instead of writing out container year_2000 := ..., container year_2010 := ..., container year_2020 := ... by hand, you define the logic once and let for_each create the containers for each element in a years domain unit.
for_each_ind: the modern variant
Since GeoDMS version 7.163, the original for_each family of functions is gradually being replaced by the more flexible for_each_ind function. The suffix _ind stands for indirect: the function's options are passed as a string in the first argument, rather than being encoded in the function name itself.
It is recommended to use for_each_ind in new configurations. The older for_each_* variants are still supported for backwards compatibility.
syntax
for_each (legacy):
container result := for_each_<options>(name_attribute, ...other arguments...);
for_each_ind (recommended):
container result := for_each_ind('<options>', name_attribute, ...other arguments...);
The options string controls which arguments the function expects. The possible option characters are:
CharacterMeaningnname for each new item (always required, and always first)eexpression for each new itemttemplate to be instantiated for each new itemd[n]domain unit; optional n if units come from a named containerv[n]values unit; optional n if units come from a named containerllabel propertyddescription propertya[t]storagename; optional t for storage typessqlstring propertyccdf propertyuurl property
The | in the notation [e|t] means exactly one of the two must be selected: either an expression (e) or a template (t), but not both.
example 1: simple parameters from a domain
Generate a parameter for each province, with the number of inhabitants as its value:
container regions := for_each_ind(
     'nedvld'                                  // options: name, expression, domain, values, label, description
    ,Relational/Region/Name                    // name attribute
    ,'Relational/Region/NrInhabitants[rel]'    // expression (indirect)
    ,void                                      // domain unit
    ,uint32                                    // values unit
    ,Relational/Region/Label                   // label
    ,Relational/Region/Descr                   // description
);
Given this input domain:
NameNrInhabitantsLabelDescrNoordHolland550ZuidHolland1025Utrecht300NoordBrabant300Gelderland0
The result is a container regions with a parameter for each province, named after the province, containing the number of inhabitants.
Note the indirect expression syntax: 'Relational/Region/NrInhabitants[rel]' is a string that GeoDMS evaluates in the context of each generated item. The placeholder [rel] refers to the index of the current element in the domain unit.
Reading tip: for more information on [indirect expression](https://geodms.nl/docs/indirect-expression.html)s, see the page: indirect expression
example 2: reading files dynamically
Generate an attribute for each factor by reading a .tif file per factor:
container FactorData := for_each_ind(
     'ndvnda'                                          // options: name, domain, values (named container), description, storagename
    ,MetaData/Factors/Name                             // name attribute
    ,Geography/Albers1kmGrid                           // domain unit
    ,Units                                             // container where values units are found
    ,MetaData/Factors/ValuesUnit                       // values unit (looked up in Units container)
    ,MetaData/Factors/Descr                            // description
    ,'%sourceDataProjDir%/' + FileName + '.tif'        // storage name
);
This is a common pattern when working with a large collection of raster files that share the same spatial domain but have different value types. The metadata (names, units, file paths) is stored in a small lookup table, and for_each_ind generates the reading configuration automatically.
example 3: using a template with for_each_ind
When the generated items need subitems of their own, a template is used instead of an expression. The t option triggers this:
Template YearTemplate
{
  // begin case parameters
  parameter<string> year_name;
  // end case parameters

  attribute<uint32> population (grid) :=
      read(gridDomain, '%SourceDataDir%/pop/' + year_name + '.tif', gdal.grid);

  attribute<uint32> pop_per_municipality (municipalities) :=
      sum(population, grid/municipality_rel);
}

container PopulationByYear := for_each_ind(
     'nt'                   // options: name, template
    ,period/Name            // name attribute (e.g. '2000', '2010', '2020', '2030')
    ,YearTemplate           // template to instantiate
);
The result is a container PopulationByYear with a subcontainer for each year, each containing a population grid and a pop_per_municipality attribute.
example 4: reading shapefiles per category
container Read_Shapefiles := for_each_ind(
     'nxat'
    ,Classifications/Services/name
    ,uint32
    ,'%ProjDir%/Data/src/' + Services/name + '_selection.shp'
    ,'gdal.vect'
);
Here x specifies the value type directly (rather than looking it up from a container), and at sets both the storage name and the storage type.
be aware: performance
The evaluation of a for_each_ind (and its predecessors) is triggered when the GeoDMS GUI generates the meta/scheme information for the tree — i.e. when you expand items in the tree view. If the name argument or any other argument depends on reading large primary data files or performing complex calculations, this can make the tree view slow to expand.
Advice: keep the arguments to for_each_ind as lightweight as possible. Use small metadata tables (e.g. a simple list of names stored as a parameter or in a small FSS file) rather than deriving names from large datasets.
[asitemname](https://geodms.nl/docs/asitemname.html)
The attribute used as the name argument must contain values that are valid as GeoDMS item names (alphanumeric and underscores only, not starting with a digit). If your names contain spaces or other special characters, use the asitemname function to convert them:
container results := for_each_ind(
     'ne'
    ,asitemname(MyDomain/RawNames)
    ,'some_expression[rel]'
);

combining templates and for_each_ind
Templates and for_each_ind are most powerful when combined. A common pattern in real-world GeoDMS models is:

Define a template that captures the full analysis for one scenario or dataset.
Use for_each_ind to instantiate that template for each element of a scenario domain unit.

Template ScenarioAnalysis
{
  // begin case parameters
  parameter<string> scenario_name;
  // end case parameters

  attribute<float32> suitability (grid) :=
      read(gridDomain, '%ProjDir%/suitability/' + scenario_name + '.tif', gdal.grid);

  attribute<float32> mean_suitability_per_region (regions) :=
      mean(suitability, grid/region_rel);
}

container Scenarios := for_each_ind(
     'nt'
    ,ScenarioList/name
    ,ScenarioAnalysis
);
This approach scales gracefully: adding a new scenario requires only adding a row to ScenarioList, with no changes to the analysis logic.

try it yourself!
In this exercise, you will apply templates and for_each_ind to refactor a configuration that repeats the same analysis logic for multiple land-use types.

Download the project [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip) and unzip to a folder like C:/prj/GeoDMSAcademy.
Open the file exercise.dms in the GeoDMS_Academy\meta_scripting\cfg subfolder with the GeoDMS GUI.
The configuration currently contains three separate containers — residential, commercial and industrial — each with an identical set of calculations applied to different input data. The code works correctly but is highly repetitive.

We ask you to refactor the configuration by:

Defining a template that captures the shared calculation logic. Which items are the case parameters?
Replacing the three containers with three case instantiations of your new template.
(Advanced) Add a metadata table LandUseTypes with the names and file paths for each land-use type, and use for_each_ind to generate the three cases automatically.

Check your result against the result.dms file in the same subfolder.

Go to previous module: [Module 2, Loading and storing data sources](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-2,-Loading-and-storing-data-sources)
Go to next module: [Module 3, Basic analyses with vector data](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-3,-Basic-analyses-with-vector-data)
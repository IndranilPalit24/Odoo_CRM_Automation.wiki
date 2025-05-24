<html>
<body>
<!--StartFragment--><h1 data-start="145" data-end="179">🚀 Odoo CRM Automation Framework</h1>
<p data-start="181" data-end="452">This is a <strong data-start="191" data-end="232">Java-Maven based automation framework</strong> designed to test the <a data-start="254" data-end="287" class="" rel="noopener" target="_new" href="https://abc-company5.odoo.com/odoo">Odoo CRM</a> application. It follows best practices like <strong data-start="332" data-end="359">Page Object Model (POM)</strong>, <strong data-start="361" data-end="384">Data-Driven Testing</strong>, and integrates <strong data-start="401" data-end="417">Cucumber BDD</strong> for human-readable test scenarios.</p>
<hr data-start="454" data-end="457">
<h2 data-start="459" data-end="490">🔧 Technologies &amp; Tools Used</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Tool/Library | Purpose
-- | --
Java 21 | Core programming language
Maven | Project and dependency management
Selenium 4.32.0 | Web UI automation
Cucumber 7.22.2 | Behavior-driven development (BDD)
JUnit 4.13.2 | Test execution framework
ExtentReports | Reporting with Cucumber7 adapter
WebDriverManager 6.1.0 | Automatic browser driver management
TestNG (optional) | For optional test lifecycle management

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1253" data-end="1256">
<h2 data-start="1258" data-end="1282">🗂️ Project Structure</h2>
<pre class="overflow-visible!" data-start="1284" data-end="2195"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">less</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">Odoo_CRM_Automation</span></span><span>
├── </span><span><span class="hljs-selector-tag">src</span></span><span>
│   ├── </span><span><span class="hljs-selector-tag">main</span></span><span>
│   │   ├── </span><span><span class="hljs-selector-tag">java</span></span><span>
│   │   │   ├── </span><span><span class="hljs-selector-tag">DataProvider</span></span><span>       → </span><span><span class="hljs-selector-tag">WebDriver</span></span><span> </span><span><span class="hljs-selector-tag">management</span></span><span> (DriverFactory)
│   │   │   ├── </span><span><span class="hljs-selector-tag">Pages</span></span><span>              → </span><span><span class="hljs-selector-tag">Page</span></span><span> </span><span><span class="hljs-selector-tag">Object</span></span><span> </span><span><span class="hljs-selector-tag">classes</span></span><span> (e.g., Loginpage)
│   │   │   └── </span><span><span class="hljs-selector-tag">Utility</span></span><span>            → </span><span><span class="hljs-selector-tag">Helpers</span></span><span> </span><span><span class="hljs-selector-tag">like</span></span><span> </span><span><span class="hljs-selector-tag">ConfigReader</span></span><span>
│   │   └── </span><span><span class="hljs-selector-tag">resources</span></span><span>              → (Optional) </span><span><span class="hljs-selector-tag">static</span></span><span> </span><span><span class="hljs-selector-tag">data</span></span><span> </span><span><span class="hljs-selector-tag">or</span></span><span> </span><span><span class="hljs-selector-tag">files</span></span><span>
│   └── </span><span><span class="hljs-selector-tag">test</span></span><span>
│       ├── </span><span><span class="hljs-selector-tag">java</span></span><span>
│       │   ├── </span><span><span class="hljs-selector-tag">Hooks</span></span><span>              → </span><span><span class="hljs-selector-tag">Cucumber</span></span><span> </span><span><span class="hljs-selector-tag">lifecycle</span></span><span> </span><span><span class="hljs-selector-tag">hooks</span></span><span> (</span><span><span class="hljs-variable">@Before</span></span><span>, </span><span><span class="hljs-variable">@After</span></span><span>)
│       │   ├── </span><span><span class="hljs-selector-tag">Runner</span></span><span>             → </span><span><span class="hljs-selector-tag">Test</span></span><span> </span><span><span class="hljs-selector-tag">runner</span></span><span> </span><span><span class="hljs-selector-tag">class</span></span><span> </span><span><span class="hljs-selector-tag">for</span></span><span> </span><span><span class="hljs-selector-tag">Cucumber</span></span><span>
│       │   └── </span><span><span class="hljs-selector-tag">StepDefinition</span></span><span>     → </span><span><span class="hljs-selector-tag">Step</span></span><span> </span><span><span class="hljs-selector-tag">definitions</span></span><span> </span><span><span class="hljs-selector-tag">for</span></span><span> </span><span><span class="hljs-selector-tag">Gherkin</span></span><span> </span><span><span class="hljs-selector-tag">steps</span></span><span>
│       └── </span><span><span class="hljs-selector-tag">resources</span></span><span>
│           ├── </span><span><span class="hljs-selector-tag">Config</span></span><span>             → </span><span><span class="hljs-selector-tag">Application</span></span><span> </span><span><span class="hljs-selector-tag">properties</span></span><span> (config.properties)
│           └── </span><span><span class="hljs-selector-tag">Feature</span></span><span>            → </span><span><span class="hljs-selector-tag">Gherkin</span></span><span> </span><span><span class="hljs-selector-tag">test</span></span><span> </span><span><span class="hljs-selector-tag">scenarios</span></span><span> (Login.feature)
├── </span><span><span class="hljs-selector-tag">pom</span></span><span><span class="hljs-selector-class">.xml</span></span><span>                     → </span><span><span class="hljs-selector-tag">Project</span></span><span> </span><span><span class="hljs-selector-tag">dependencies</span></span><span> </span><span><span class="hljs-selector-tag">and</span></span><span> </span><span><span class="hljs-selector-tag">build</span></span><span> </span><span><span class="hljs-selector-tag">config</span></span><span>
└── </span><span><span class="hljs-selector-tag">target</span></span><span>                      → </span><span><span class="hljs-selector-tag">Compiled</span></span><span> </span><span><span class="hljs-selector-tag">code</span></span><span> </span><span><span class="hljs-selector-tag">and</span></span><span> </span><span><span class="hljs-selector-tag">test</span></span><span> </span><span><span class="hljs-selector-tag">reports</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2197" data-end="2200">
<h2 data-start="2202" data-end="2230">📸 Screenshots on Failure</h2>
<p data-start="2232" data-end="2364">The framework captures <strong data-start="2255" data-end="2284">screenshots automatically</strong> for failed scenarios using Cucumber Hooks and attaches them to the test report.</p>
<pre class="overflow-visible!" data-start="2366" data-end="2711"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@After(order = 1)</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">takeScreenShot</span></span><span><span class="hljs-params">(Scenario scenario)</span></span><span> {
    </span><span><span class="hljs-keyword">if</span></span><span> (scenario.isFailed()) {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">screenshotName</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> scenario.getName().replaceAll(</span><span><span class="hljs-string">" "</span></span><span>, </span><span><span class="hljs-string">"_"</span></span><span>);
        </span><span><span class="hljs-type">byte</span></span><span>[] screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
        scenario.attach(screenshot, </span><span><span class="hljs-string">"image/png"</span></span><span>, screenshotName);
    }
}
</span></span></code></div></div></pre>
<hr data-start="2713" data-end="2716">
<h2 data-start="2718" data-end="2740">⚙️ How to Run Tests</h2>
<ol data-start="2742" data-end="3037">
<li data-start="2742" data-end="2885">
<p data-start="2745" data-end="2769"><strong data-start="2745" data-end="2769">Clone the repository</strong></p>
<pre class="overflow-visible!" data-start="2773" data-end="2885"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span><span class="hljs-built_in">clone</span></span><span> https://github.com/&lt;your-username&gt;/Odoo_CRM_Automation.git
</span><span><span class="hljs-built_in">cd</span></span><span> Odoo_CRM_Automation
</span></span></code></div></div></pre>
</li>
<li data-start="2887" data-end="2944">
<p data-start="2890" data-end="2908"><strong data-start="2890" data-end="2908">Run from Maven</strong></p>
<pre class="overflow-visible!" data-start="2912" data-end="2944"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mvn clean </span><span><span class="hljs-built_in">test</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="2946" data-end="3037">
<p data-start="2949" data-end="3037"><strong data-start="2949" data-end="2970">TestNG (optional)</strong><br>
Update runner class or XML if you want to run tests via TestNG.</p>
</li>
</ol>
<hr data-start="3039" data-end="3042">
<h2 data-start="3044" data-end="3057">📑 Reports</h2>
<ul data-start="3059" data-end="3256">
<li data-start="3059" data-end="3181">
<p data-start="3061" data-end="3181"><strong data-start="3061" data-end="3078">ExtentReports</strong> integration is configured using <code data-start="3111" data-end="3144">extentreports-cucumber7-adapter</code>, which provides rich HTML reporting.</p>
</li>
<li data-start="3182" data-end="3256">
<p data-start="3184" data-end="3256">Reports are generated automatically under <code data-start="3226" data-end="3234">target</code> after test execution.</p>
</li>
</ul>
<hr data-start="3258" data-end="3261">
<h2 data-start="3263" data-end="3274">🔍 Notes</h2>
<ul data-start="3276" data-end="3488">
<li data-start="3276" data-end="3342">
<p data-start="3278" data-end="3342">Built-in support for <strong data-start="3299" data-end="3321">parallel execution</strong> via Surefire plugin.</p>
</li>
<li data-start="3343" data-end="3439">
<p data-start="3345" data-end="3439">Uses <code data-start="3350" data-end="3369">config.properties</code> file to manage environment-specific variables like URL, browser, etc.</p>
</li>
<li data-start="3440" data-end="3488">
<p data-start="3442" data-end="3488">Designed for scalability and easy maintenance.</p></li></ul><!--EndFragment-->
</body>
</html>
🚀 Odoo CRM Automation Framework
This is a Java-Maven based automation framework designed to test the [Odoo CRM](https://www.odoo.com/) application. It follows best practices like Page Object Model (POM), Data-Driven Testing, and integrates Cucumber BDD for human-readable test scenarios.

🔧 Technologies & Tools Used
Tool/Library	Purpose
Java 21	Core programming language
Maven	Project and dependency management
Selenium 4.32.0	Web UI automation
Cucumber 7.22.2	Behavior-driven development (BDD)
JUnit 4.13.2	Test execution framework
ExtentReports	Reporting with Cucumber7 adapter
WebDriverManager 6.1.0	Automatic browser driver management
TestNG (optional)	For optional test lifecycle management

🗂️ Project Structure
less
Copy
Edit
Odoo_CRM_Automation
├── src
│   ├── main
│   │   ├── java
│   │   │   ├── DataProvider       → WebDriver management (DriverFactory)
│   │   │   ├── Pages              → Page Object classes (e.g., Loginpage)
│   │   │   └── Utility            → Helpers like ConfigReader
│   │   └── resources              → (Optional) static data or files
│   └── test
│       ├── java
│       │   ├── Hooks              → Cucumber lifecycle hooks (@Before, @After)
│       │   ├── Runner             → Test runner class for Cucumber
│       │   └── StepDefinition     → Step definitions for Gherkin steps
│       └── resources
│           ├── Config             → Application properties (config.properties)
│           └── Feature            → Gherkin test scenarios (Login.feature)
├── pom.xml                     → Project dependencies and build config
└── target                      → Compiled code and test reports
📸 Screenshots on Failure
The framework captures screenshots automatically for failed scenarios using Cucumber Hooks and attaches them to the test report.

java
Copy
Edit
@After(order = 1)
public void takeScreenShot(Scenario scenario) {
    if (scenario.isFailed()) {
        String screenshotName = scenario.getName().replaceAll(" ", "_");
        byte[] screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
        scenario.attach(screenshot, "image/png", screenshotName);
    }
}
⚙️ How to Run Tests
Clone the repository

bash
Copy
Edit
git clone https://github.com/<your-username>/Odoo_CRM_Automation.git
cd Odoo_CRM_Automation
Run from Maven

bash
Copy
Edit
mvn clean test
TestNG (optional)
Update runner class or XML if you want to run tests via TestNG.

📑 Reports
ExtentReports integration is configured using extentreports-cucumber7-adapter, which provides rich HTML reporting.

Reports are generated automatically under target after test execution.

🔍 Notes
Built-in support for parallel execution via Surefire plugin.

Uses config.properties file to manage environment-specific variables like URL, browser, etc.

Designed for scalability and easy maintenance.
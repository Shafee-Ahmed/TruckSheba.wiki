
# 📘 Nextra Documentation

**Authors:** Shadman Shakib Shaan, Sadat Rahin, Shafee Ahmed, Ibnul Labib, Usama Nafiue  
**Logo:**  
<img src="https://raw.githubusercontent.com/shuding/nextra/main/public/banner.png" width="600" alt="Nextra Logo">

---

## 🧩 Introduction

### What is Nextra?

**Nextra** is a **Next.js-based documentation framework** that helps developers create **modern, fast, and highly customizable** documentation websites effortlessly.

With Nextra, you can write documentation in **Markdown or MDX**, and it automatically handles:
- Sidebar navigation  
- Search integration  
- Theming (Light/Dark mode)  
- Table of contents  
- Syntax highlighting  
- and more!

It’s the same engine used by **Next.js Docs**, **Vercel Docs**, and **Tailwind CSS Docs**.

---

## 🧱 Core Features

| Feature | Description |
|----------|-------------|
| 🪶 **MDX Support** | Write content using Markdown with embedded React components. |
| 🎨 **Beautiful Themes** | Comes with built-in documentation and blog themes. |
| ⚡ **Powered by Next.js** | Supports all Next.js features like fast refresh, routing, and SEO. |
| 🧭 **Automatic Sidebar & TOC** | Generates navigation automatically from your file structure. |
| 🔍 **Search Ready** | Supports Algolia and custom search providers. |
| 🌗 **Dark Mode** | Built-in theme toggling support. |
| 🧩 **Extensible** | Easily extend with React components and custom layouts. |

---

## ⚙️ Installation

### 1️⃣ Create a New Project

```bash
npx create-next-app my-docs

<html>
<body>
<!--StartFragment--><h3 data-start="1854" data-end="1888">2️⃣ Navigate into Your Project</h3>
<pre class="overflow-visible!" data-start="1890" data-end="1912"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> my-docs
</span></span></code></div></div></pre>
<h3 data-start="1914" data-end="1946">3️⃣ Install Nextra and Theme</h3>
<pre class="overflow-visible!" data-start="1948" data-end="1996"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npm install nextra nextra-theme-docs
</span></span></code></div></div></pre>
<p data-start="1998" data-end="2011">or with Yarn:</p>
<pre class="overflow-visible!" data-start="2013" data-end="2058"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>yarn add nextra nextra-theme-docs
</span></span></code></div></div></pre>
<h3 data-start="2060" data-end="2094">4️⃣ Configure <code data-start="2078" data-end="2094">next.config.js</code></h3>
<pre class="overflow-visible!" data-start="2096" data-end="2264"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-comment">// next.config.js</span></span><span>
</span><span><span class="hljs-keyword">const</span></span><span> withNextra = </span><span><span class="hljs-built_in">require</span></span><span>(</span><span><span class="hljs-string">'nextra'</span></span><span>)({
  </span><span><span class="hljs-attr">theme</span></span><span>: </span><span><span class="hljs-string">'nextra-theme-docs'</span></span><span>,
  </span><span><span class="hljs-attr">themeConfig</span></span><span>: </span><span><span class="hljs-string">'./theme.config.js'</span></span><span>,
});

</span><span><span class="hljs-variable language_">module</span></span><span>.</span><span><span class="hljs-property">exports</span></span><span> = </span><span><span class="hljs-title function_">withNextra</span></span><span>();
</span></span></code></div></div></pre>
<h3 data-start="2266" data-end="2305">5️⃣ Create Your Documentation Pages</h3>
<pre class="overflow-visible!" data-start="2307" data-end="2391"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pages/
 ├── index.md
 ├── getting-started.md
 └── guides/
      └── setup.md
</span></span></code></div></div></pre>
<hr data-start="2393" data-end="2396">
<h2 data-start="2398" data-end="2422">Writing Documentation</h2>
<h3 data-start="2424" data-end="2444">Markdown Example</h3>
<pre class="overflow-visible!" data-start="2446" data-end="2576"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-md"><span><span><span class="hljs-section"># 🚀 Getting Started</span></span><span>

Welcome to your Nextra documentation site!

To edit this page, modify </span><span><span class="hljs-code">`/pages/getting-started.md`</span></span><span>.
</span></span></code></div></div></pre>
<h3 data-start="2578" data-end="2612">MDX Example (React Components)</h3>
<pre class="overflow-visible!" data-start="2614" data-end="2698"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-jsx"><span><span>&lt;button onClick={</span><span><span class="hljs-function">() =&gt;</span></span><span> </span><span><span class="hljs-title function_">alert</span></span><span>(</span><span><span class="hljs-string">'Hello from Nextra!'</span></span><span>)}&gt;
  </span><span><span class="hljs-title class_">Click</span></span><span> </span><span><span class="hljs-title class_">Me</span></span><span>
&lt;/button&gt;
</span></span></code></div></div></pre>
<hr data-start="2700" data-end="2703">
<h2 data-start="2705" data-end="2727">Theme Configuration</h2>
<p data-start="2729" data-end="2808"><code data-start="2729" data-end="2746">theme.config.js</code> allows you to configure logo, footer, project link, and more.</p>
<pre class="overflow-visible!" data-start="2810" data-end="3065"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">export</span></span><span> </span><span><span class="hljs-keyword">default</span></span><span> {
  </span><span><span class="hljs-attr">logo</span></span><span>: </span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">span</span></span></span></span><span>&gt;🚀 My Docs</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">span</span></span></span><span>&gt;,
  </span><span><span class="hljs-attr">project</span></span><span>: {
    </span><span><span class="hljs-attr">link</span></span><span>: </span><span><span class="hljs-string">'https://github.com/username/my-docs'</span></span><span>,
  },
  </span><span><span class="hljs-attr">docsRepositoryBase</span></span><span>: </span><span><span class="hljs-string">'https://github.com/username/my-docs/blob/main/'</span></span><span>,
  </span><span><span class="hljs-attr">footer</span></span><span>: {
    </span><span><span class="hljs-attr">text</span></span><span>: </span><span><span class="hljs-string">'© 2025 My Documentation'</span></span><span>,
  },
};
</span></span></code></div></div></pre>
<hr data-start="3067" data-end="3070">
<h2 data-start="3072" data-end="3096">Sidebar Customization</h2>
<p data-start="3098" data-end="3140">Use <code data-start="3102" data-end="3114">_meta.json</code> to organize your sidebar:</p>
<pre class="overflow-visible!" data-start="3142" data-end="3289"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"index"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Introduction"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"getting-started"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Getting Started"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"guides"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Guides"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"directory"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3291" data-end="3294">
<h2 data-start="3296" data-end="3315">Dark Mode Toggle</h2>
<pre class="overflow-visible!" data-start="3317" data-end="3608"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-jsx"><span><span><span class="hljs-keyword">import</span></span><span> { useTheme } </span><span><span class="hljs-keyword">from</span></span><span> </span><span><span class="hljs-string">'next-themes'</span></span><span>;

</span><span><span class="hljs-keyword">export</span></span><span> </span><span><span class="hljs-keyword">default</span></span><span> </span><span><span class="hljs-keyword">function</span></span><span> </span><span><span class="hljs-title function_">ThemeToggle</span></span><span>(</span><span><span class="hljs-params"></span></span><span>) {
  </span><span><span class="hljs-keyword">const</span></span><span> { theme, setTheme } = </span><span><span class="hljs-title function_">useTheme</span></span><span>();
  </span><span><span class="hljs-keyword">return</span></span><span> (
    </span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">button</span></span></span></span><span> </span><span><span class="hljs-attr">onClick</span></span><span>=</span><span><span class="hljs-string">{()</span></span><span> =&gt; setTheme(theme === 'dark' ? 'light' : 'dark')}&gt;
      Toggle {theme === 'dark' ? 'Light' : 'Dark'}
    </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">button</span></span></span><span>&gt;
  );
}
</span></span></code></div></div></pre>
<hr data-start="3610" data-end="3613">
<h2 data-start="3615" data-end="3638">Using MDX Components</h2>
<pre class="overflow-visible!" data-start="3640" data-end="3838"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-jsx"><span><span><span class="hljs-keyword">import</span></span><span> { </span><span><span class="hljs-title class_">Callout</span></span><span> } </span><span><span class="hljs-keyword">from</span></span><span> </span><span><span class="hljs-string">'nextra-theme-docs'</span></span><span>;

# 💡 </span><span><span class="hljs-title class_">Tip</span></span><span>

&lt;</span><span><span class="hljs-title class_">Callout</span></span><span> type=</span><span><span class="hljs-string">"info"</span></span><span> emoji=</span><span><span class="hljs-string">"💡"</span></span><span>&gt;
  </span><span><span class="hljs-title class_">Nextra</span></span><span> allows combining </span><span><span class="hljs-title class_">Markdown</span></span><span> </span><span><span class="hljs-keyword">with</span></span><span> </span><span><span class="hljs-title class_">React</span></span><span> components </span><span><span class="hljs-keyword">for</span></span><span> interactive documentation.
&lt;/</span><span><span class="hljs-title class_">Callout</span></span><span>&gt;
</span></span></code></div></div></pre>
<hr data-start="3840" data-end="3843">
<h2 data-start="3845" data-end="3858">Deployment</h2>
<p data-start="3860" data-end="3875">Deploy options:</p>
<ul data-start="3877" data-end="3934">
<li data-start="3877" data-end="3905">
<p data-start="3879" data-end="3905"><strong data-start="3879" data-end="3903">Vercel (Recommended)</strong></p>
</li>
<li data-start="3906" data-end="3917">
<p data-start="3908" data-end="3917">Netlify</p>
</li>
<li data-start="3918" data-end="3934">
<p data-start="3920" data-end="3934">GitHub Pages</p>
</li>
</ul>
<p data-start="3936" data-end="3953">Deploy to Vercel:</p>
<pre class="overflow-visible!" data-start="3955" data-end="3984"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npx vercel --prod
</span></span></code></div></div></pre>
<hr data-start="3986" data-end="3989">
<h2 data-start="3991" data-end="4010">Example Tutorial</h2>
<p data-start="4012" data-end="4121"><strong data-start="4012" data-end="4031">Click to Watch:</strong> <a data-start="4032" data-end="4121" rel="noopener" target="_new" class="decorated-link" href="https://www.youtube.com/results?search_query=Nextra+Docs+Setup">Nextra Docs Setup Guide<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="4123" data-end="4126">
<h2 data-start="4128" data-end="4159">Advantages and Disadvantages</h2>
<h3 data-start="4161" data-end="4175">Advantages</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Advantage | Description
-- | --
🪶 Simple Setup | Minimal configuration required.
⚡ High Performance | Built on Next.js for speed and SEO.
🧩 Markdown + React | Combine documentation with interactive components.
🎨 Modern Design | Responsive layout with built-in dark mode.
🔍 SEO Friendly | Supports meta tags, sitemap, and structured data.

</div></div>
<p data-start="5244" data-end="5393">In conclusion, <strong data-start="5259" data-end="5269">Nextra</strong> is a powerful framework balancing <strong data-start="5304" data-end="5350">simplicity, customization, and performance</strong>, ideal for modern documentation workflows.</p>
<hr data-start="5395" data-end="5398">
<h2 data-start="5400" data-end="5413">References</h2>
<ul data-start="5415" data-end="5683">
<li data-start="5415" data-end="5465">
<p data-start="5417" data-end="5465"><a data-start="5417" data-end="5463" rel="noopener" target="_new" class="decorated-link cursor-pointer">Official Nextra Website<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="5466" data-end="5531">
<p data-start="5468" data-end="5531"><a data-start="5468" data-end="5529" rel="noopener" target="_new" class="decorated-link" href="https://github.com/shuding/nextra">Nextra GitHub Repository<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="5532" data-end="5592">
<p data-start="5534" data-end="5592"><a data-start="5534" data-end="5590" rel="noopener" target="_new" class="decorated-link cursor-pointer">Nextra Theme Docs<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="5593" data-end="5640">
<p data-start="5595" data-end="5640"><a data-start="5595" data-end="5638" rel="noopener" target="_new" class="decorated-link cursor-pointer">Next.js Official Site<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="5641" data-end="5683">
<p data-start="5643" data-end="5683"><a data-start="5643" data-end="5683" rel="noopener" target="_new" class="decorated-link cursor-pointer">Deploy with Vercel</a></p></li></ul><!--EndFragment-->
</body>
</html>2️⃣ Navigate into Your Project
cd my-docs

3️⃣ Install Nextra and Theme
npm install nextra nextra-theme-docs


or with Yarn:

yarn add nextra nextra-theme-docs

4️⃣ Configure next.config.js
// next.config.js
const withNextra = require('nextra')({
  theme: 'nextra-theme-docs',
  themeConfig: './theme.config.js',
});

module.exports = withNextra();

5️⃣ Create Your Documentation Pages
pages/
 ├── index.md
 ├── getting-started.md
 └── guides/
      └── setup.md

Writing Documentation
Markdown Example
# 🚀 Getting Started

Welcome to your Nextra documentation site!

To edit this page, modify `/pages/getting-started.md`.

MDX Example (React Components)
<button onClick={() => alert('Hello from Nextra!')}>
  Click Me
</button>

Theme Configuration

theme.config.js allows you to configure logo, footer, project link, and more.

export default {
  logo: <span>🚀 My Docs</span>,
  project: {
    link: 'https://github.com/username/my-docs',
  },
  docsRepositoryBase: 'https://github.com/username/my-docs/blob/main/',
  footer: {
    text: '© 2025 My Documentation',
  },
};

Sidebar Customization

Use _meta.json to organize your sidebar:

{
  "index": "Introduction",
  "getting-started": "Getting Started",
  "guides": {
    "title": "Guides",
    "type": "directory"
  }
}

Dark Mode Toggle
import { useTheme } from 'next-themes';

export default function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  return (
    <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
      Toggle {theme === 'dark' ? 'Light' : 'Dark'}
    </button>
  );
}

Using MDX Components
import { Callout } from 'nextra-theme-docs';

# 💡 Tip

<Callout type="info" emoji="💡">
  Nextra allows combining Markdown with React components for interactive documentation.
</Callout>

Deployment

Deploy options:

Vercel (Recommended)

Netlify

GitHub Pages

Deploy to Vercel:

npx vercel --prod

Example Tutorial

Click to Watch: [Nextra Docs Setup Guide](https://www.youtube.com/results?search_query=Nextra+Docs+Setup)

Advantages and Disadvantages
Advantages
Advantage	Description
🪶 Simple Setup	Minimal configuration required.
⚡ High Performance	Built on Next.js for speed and SEO.
🧩 Markdown + React	Combine documentation with interactive components.
🎨 Modern Design	Responsive layout with built-in dark mode.
🔍 SEO Friendly	Supports meta tags, sitemap, and structured data.
Disadvantages
Disadvantage	Description
⚙️ Requires Next.js Knowledge	Basic React/Next.js knowledge recommended.
📘 Limited for Non-JS Projects	Best suited for JavaScript/TypeScript projects.
🎨 Customization Complexity	Advanced theming requires CSS/React knowledge.
🧭 No Built-in Versioning	Versioned docs need manual setup.
Summary
Aspect	Description
Framework	Next.js-based
Language Support	Markdown, MDX
Output	Static documentation website
Customization	React components and config
Best Use Case	Documentation sites, blogs, product guides

In conclusion, Nextra is a powerful framework balancing simplicity, customization, and performance, ideal for modern documentation workflows.

References

Official Nextra Website

[Nextra GitHub Repository](https://github.com/shuding/nextra)

Nextra Theme Docs

Next.js Official Site

Deploy with Vercel
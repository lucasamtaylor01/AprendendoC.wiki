<html><head></head><body><h1>C notes: <code>M_PI</code> and <code>-lm</code></h1>
<h2>1. <code>M_PI</code> (exercise 09)</h2>
<p><strong>What it is:</strong> the value of π, defined as a constant in <code>math.h</code>.</p>
<p><strong>How to use it (Linux / Pop!_OS):</strong> just include <code>math.h</code>. No <code>#define</code> needed.</p>
<pre><code class="language-c">#include &lt;stdio.h&gt;
#include &lt;math.h&gt;

int main() {
    double graus = 90;
    double radianos = graus * M_PI / 180;
    printf("%.2f\n", radianos);   // 1.57
    return 0;
}
</code></pre>
<pre><code>gcc -o teste ex09.c
</code></pre>
<p><strong>Remember:</strong></p>
<ul>
<li><code>M_PI</code> is <strong>not</strong> standard C. glibc provides it by default, but it's hidden with <code>-std=c11</code> / <code>-std=c99</code>.</li>
<li><code>#define _USE_MATH_DEFINES</code> is only for <strong>Windows (MSVC)</strong>, and it must come <strong>before</strong> <code>#include &lt;math.h&gt;</code>.</li>
<li>Never write <code>#define M_PI</code> without a value, because it becomes empty and breaks your code.</li>
<li>Portable fallback, if <code>M_PI</code> is ever missing:</li>
</ul>
<pre><code class="language-c">#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif
</code></pre>
<h2>2. <code>-lm</code> (exercise 11)</h2>
<p><strong>What it is:</strong> a linker flag meaning "link the <strong>m</strong>ath library" (<code>libm</code>).</p>
<p><strong>When to use it:</strong> whenever you call a <strong>function</strong> from <code>math.h</code> (<code>pow</code>, <code>sqrt</code>, <code>sin</code>, <code>cos</code>, <code>log</code>…).</p>
<pre><code class="language-c">#include &lt;stdio.h&gt;
#include &lt;math.h&gt;

int main() {
    double raio = 2.0;
    double area = M_PI * pow(raio, 2.0);
    printf("%.2f\n", area);   // 12.57
    return 0;
}
</code></pre>
<pre><code>gcc -o teste ex11.c -lm
</code></pre>
<p><strong>Why it's needed:</strong></p>
<ul>
<li><code>#include &lt;math.h&gt;</code> → <em>declares</em> <code>pow</code> (tells the compiler it exists).</li>
<li><code>-lm</code> → gives the linker the actual <em>code</em> of <code>pow</code>.</li>
<li>Without it: <code>undefined reference to 'pow'</code>, an error from <code>ld</code>, the linker.</li>
</ul>
<p><strong>Remember:</strong></p>
<ul>
<li>Put <code>-lm</code> <strong>at the end</strong> of the command.</li>
<li>Constants like <code>M_PI</code> don't need <code>-lm</code>, only functions do.</li>
<li><code>man 3 pow</code> shows "Link with -lm" at the top.</li>
</ul>
<h2>Quick summary</h2>

You use… | Need #include <math.h> | Need -lm
-- | -- | --
M_PI only | ✅ | ❌
pow, sqrt, sin… | ✅ | ✅

</body></html>
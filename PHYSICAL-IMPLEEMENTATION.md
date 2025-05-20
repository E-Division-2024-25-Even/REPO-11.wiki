<html>
<body>
<!--StartFragment--><h3 data-start="222" data-end="265"><strong data-start="226" data-end="265">1. What is Physical Implementation?</strong></h3>
<p data-start="266" data-end="490">Physical implementation means <strong data-start="296" data-end="330">building a real, working model</strong> of the colour sorting system using electronic and mechanical components. It allows you to test real-world performance, accuracy, and efficiency of your design.</p>
<hr data-start="492" data-end="495">
<h3 data-start="497" data-end="517"><strong data-start="501" data-end="517">2. Objective</strong></h3>
<p data-start="518" data-end="570">To create a <strong data-start="530" data-end="560">working hardware prototype</strong> that can:</p>
<ul data-start="571" data-end="714">
<li data-start="571" data-end="601">
<p data-start="573" data-end="601">Detect the colour of objects</p>
</li>
<li data-start="602" data-end="642">
<p data-start="604" data-end="642">Classify them (e.g., red, green, blue)</p>
</li>
<li data-start="643" data-end="714">
<p data-start="645" data-end="714">Move them to the correct bin using actuators (e.g., servos or motors)</p>
</li>
</ul>
<hr data-start="716" data-end="719">
<h3 data-start="721" data-end="751"><strong data-start="725" data-end="751">3. Components Required</strong></h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Component | Purpose
-- | --
Arduino Uno / Nano | Main controller (processes logic)
TCS3200 / TCS34725 | Colour sensor (detects object colour)
Servo Motor / DC Motor | Moves object to correct bin
Conveyor Belt (optional) | Moves objects past the sensor
IR Sensor | Detects presence of object
Jumper Wires | For connections
Power Supply / Battery | Powers the circuit
Chassis / Base Board | Physical frame for mounting components

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1424" data-end="1427">
<h3 data-start="1429" data-end="1455"><strong data-start="1433" data-end="1455">4. Working Process</strong></h3>
<ol data-start="1456" data-end="1797">
<li data-start="1456" data-end="1534">
<p data-start="1459" data-end="1534"><strong data-start="1459" data-end="1479">Object is placed</strong> in front of the sensor (manually or using a conveyor).</p>
</li>
<li data-start="1535" data-end="1583">
<p data-start="1538" data-end="1583"><strong data-start="1538" data-end="1551">IR Sensor</strong> detects presence of the object.</p>
</li>
<li data-start="1584" data-end="1633">
<p data-start="1587" data-end="1633"><strong data-start="1587" data-end="1612">TCS3200 Colour Sensor</strong> captures RGB values.</p>
</li>
<li data-start="1634" data-end="1689">
<p data-start="1637" data-end="1689"><strong data-start="1637" data-end="1648">Arduino</strong> compares values to preset colour ranges.</p>
</li>
<li data-start="1690" data-end="1740">
<p data-start="1693" data-end="1740"><strong data-start="1693" data-end="1708">Servo Motor</strong> rotates arm to the correct bin.</p>
</li>
<li data-start="1741" data-end="1797">
<p data-start="1744" data-end="1797">Object is pushed/dropped into the <strong data-start="1778" data-end="1796">respective bin</strong>.</p>
</li>
</ol>
<hr data-start="1799" data-end="1802">
<h3 data-start="1804" data-end="1852"><strong data-start="1808" data-end="1852">5. Sample Arduino Code (TCS3200 + Servo)</strong></h3>
<pre class="overflow-visible!" data-start="1853" data-end="2965"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">cpp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;Servo.h&gt;</span></span><span>

Servo myservo;
</span><span><span class="hljs-type">int</span></span><span> s0 = </span><span><span class="hljs-number">4</span></span><span>, s1 = </span><span><span class="hljs-number">5</span></span><span>, s2 = </span><span><span class="hljs-number">6</span></span><span>, s3 = </span><span><span class="hljs-number">7</span></span><span>;
</span><span><span class="hljs-type">int</span></span><span> out = </span><span><span class="hljs-number">8</span></span><span>;

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">setup</span></span><span><span class="hljs-params">()</span></span><span> {
  Serial.</span><span><span class="hljs-built_in">begin</span></span><span>(</span><span><span class="hljs-number">9600</span></span><span>);
  </span><span><span class="hljs-built_in">pinMode</span></span><span>(s0, OUTPUT); </span><span><span class="hljs-built_in">pinMode</span></span><span>(s1, OUTPUT);
  </span><span><span class="hljs-built_in">pinMode</span></span><span>(s2, OUTPUT); </span><span><span class="hljs-built_in">pinMode</span></span><span>(s3, OUTPUT);
  </span><span><span class="hljs-built_in">pinMode</span></span><span>(out, INPUT);

  myservo.</span><span><span class="hljs-built_in">attach</span></span><span>(</span><span><span class="hljs-number">9</span></span><span>);
  </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s0, HIGH);
  </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s1, LOW);
}

</span><span><span class="hljs-function"><span class="hljs-type">int</span></span></span><span> </span><span><span class="hljs-title">readColor</span></span><span><span class="hljs-params">(<span class="hljs-type">char</span></span></span><span> color) {
  </span><span><span class="hljs-keyword">if</span></span><span> (color == </span><span><span class="hljs-string">'R'</span></span><span>) {
    </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s2, LOW); </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s3, LOW);
  } </span><span><span class="hljs-keyword">else</span></span><span> </span><span><span class="hljs-keyword">if</span></span><span> (color == </span><span><span class="hljs-string">'G'</span></span><span>) {
    </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s2, HIGH); </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s3, HIGH);
  } </span><span><span class="hljs-keyword">else</span></span><span> </span><span><span class="hljs-keyword">if</span></span><span> (color == </span><span><span class="hljs-string">'B'</span></span><span>) {
    </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s2, LOW); </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(s3, HIGH);
  }
  </span><span><span class="hljs-built_in">delay</span></span><span>(</span><span><span class="hljs-number">100</span></span><span>);
  </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-built_in">pulseIn</span></span><span>(out, LOW);
}

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">loop</span></span><span><span class="hljs-params">()</span></span><span> {
  </span><span><span class="hljs-type">int</span></span><span> red = </span><span><span class="hljs-built_in">readColor</span></span><span>(</span><span><span class="hljs-string">'R'</span></span><span>);
  </span><span><span class="hljs-type">int</span></span><span> green = </span><span><span class="hljs-built_in">readColor</span></span><span>(</span><span><span class="hljs-string">'G'</span></span><span>);
  </span><span><span class="hljs-type">int</span></span><span> blue = </span><span><span class="hljs-built_in">readColor</span></span><span>(</span><span><span class="hljs-string">'B'</span></span><span>);

  Serial.</span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"R: "</span></span><span>); Serial.</span><span><span class="hljs-built_in">print</span></span><span>(red);
  Serial.</span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">" G: "</span></span><span>); Serial.</span><span><span class="hljs-built_in">print</span></span><span>(green);
  Serial.</span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">" B: "</span></span><span>); Serial.</span><span><span class="hljs-built_in">println</span></span><span>(blue);

  </span><span><span class="hljs-keyword">if</span></span><span> (red &lt; green &amp;&amp; red &lt; blue) {
    myservo.</span><span><span class="hljs-built_in">write</span></span><span>(</span><span><span class="hljs-number">0</span></span><span>);    </span><span><span class="hljs-comment">// Move to red bin</span></span><span>
  } </span><span><span class="hljs-keyword">else</span></span><span> </span><span><span class="hljs-keyword">if</span></span><span> (green &lt; red &amp;&amp; green &lt; blue) {
    myservo.</span><span><span class="hljs-built_in">write</span></span><span>(</span><span><span class="hljs-number">90</span></span><span>);   </span><span><span class="hljs-comment">// Move to green bin</span></span><span>
  } </span><span><span class="hljs-keyword">else</span></span><span> {
    myservo.</span><span><span class="hljs-built_in">write</span></span><span>(</span><span><span class="hljs-number">180</span></span><span>);  </span><span><span class="hljs-comment">// Move to blue bin</span></span><span>
  }

  </span><span><span class="hljs-built_in">delay</span></span><span>(</span><span><span class="hljs-number">2000</span></span><span>);
}
</span></span></code></div></div></pre>
<hr data-start="2967" data-end="2970">
<h3 data-start="2972" data-end="3020"><strong data-start="2976" data-end="3020">6. Challenges in Physical Implementation</strong></h3>
<ul data-start="3021" data-end="3332">
<li data-start="3021" data-end="3099">
<p data-start="3023" data-end="3099"><strong data-start="3023" data-end="3045">Sensor calibration</strong>: Colour sensors need proper ambient light conditions.</p>
</li>
<li data-start="3100" data-end="3170">
<p data-start="3102" data-end="3170"><strong data-start="3102" data-end="3120">Motor accuracy</strong>: Servo angles must match bin positions precisely.</p>
</li>
<li data-start="3171" data-end="3249">
<p data-start="3173" data-end="3249"><strong data-start="3173" data-end="3193">Mechanical setup</strong>: Stable mounting and movement mechanisms are essential.</p>
</li>
<li data-start="3250" data-end="3332">
<p data-start="3252" data-end="3332"><strong data-start="3252" data-end="3275">Power supply issues</strong>: Motors and sensors may need separate regulated sources.</p>
</li>
</ul>
<hr data-start="3334" data-end="3337">
<h3 data-start="3339" data-end="3360"><strong data-start="3343" data-end="3360">7. Advantages</strong></h3>
<ul data-start="3361" data-end="3569">
<li data-start="3361" data-end="3393">
<p data-start="3363" data-end="3393">Real-time and tangible results</p>
</li>
<li data-start="3394" data-end="3451">
<p data-start="3396" data-end="3451">Can be demonstrated physically (e.g., in science fairs)</p>
</li>
<li data-start="3452" data-end="3510">
<p data-start="3454" data-end="3510">Builds understanding of electronics and embedded systems</p>
</li>
<li data-start="3511" data-end="3569">
<p data-start="3513" data-end="3569">Prepares the system for real-world deployment or scaling</p>
</li>
</ul>
<hr data-start="3571" data-end="3574">
<h3 data-start="3576" data-end="3599"><strong data-start="3580" data-end="3599">8. Applications</strong></h3>
<ul data-start="3600" data-end="3783">
<li data-start="3600" data-end="3654">
<p data-start="3602" data-end="3654">Recycling industry (sorting plastic/glass by colour)</p>
</li>
<li data-start="3655" data-end="3706">
<p data-start="3657" data-end="3706">Food processing (sorting candies, grains, fruits)</p>
</li>
<li data-start="3707" data-end="3751">
<p data-start="3709" data-end="3751">Pharmaceuticals (sorting capsules/tablets)</p>
</li>
<li data-start="3752" data-end="3783">
<p data-start="3754" data-end="3783">Manufacturing quality control</p></li></ul><!--EndFragment-->
</body>
</html>
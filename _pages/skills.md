---
permalink: /skills/
title: "技能树"
layout: single
author_profile: true
---

<div id="skill-trunk">
<style>
#skill-trunk{color-scheme:light;--paper:light-dark(#fffefb,#1b211f);--ink:light-dark(#424940,#d5dccf);--quiet:light-dark(#85897d,#9da998);--branch:light-dark(#929d86,#77866d);--core:light-dark(#536f52,#b9d1af);--leaf:light-dark(#c7d9c3,#394e38);--warm:light-dark(#b68b5e,#d6ae80);--warmleaf:light-dark(#ecd2ae,#624b33);background:var(--paper);color:var(--ink);font:15px/1.5 -apple-system,BlinkMacSystemFont,"PingFang SC",sans-serif;border-radius:2px;padding:30px 22px 18px}
#skill-trunk *{box-sizing:border-box}#skill-trunk h2{margin:0;font-size:25px;font-weight:550;letter-spacing:0}#skill-trunk .top{display:flex;align-items:baseline;gap:15px;padding:0 12px}#skill-trunk .top span{font-size:11px;letter-spacing:2px;color:var(--quiet)}#skill-trunk svg{display:block;width:100%;height:auto;overflow:visible}#skill-trunk .branch{stroke:var(--branch);fill:none;stroke-width:1;stroke-linecap:round}#skill-trunk .vein{stroke:var(--branch);fill:none;stroke-width:.8;opacity:.7}#skill-trunk .trunk{fill:var(--core);opacity:.58}#skill-trunk .leaf-shape{fill:var(--leaf);stroke:var(--branch);stroke-width:.7}#skill-trunk .warm-leaf{fill:var(--warmleaf);stroke:var(--warm);stroke-width:.7}#skill-trunk text{font-family:inherit;fill:var(--ink);font-size:14px;letter-spacing:.5px}#skill-trunk .small{fill:var(--quiet);font-size:11px;letter-spacing:2px}#skill-trunk .core-text{fill:var(--core);font-size:20px;font-weight:500;letter-spacing:0}#skill-trunk .node{cursor:default}#skill-trunk .node .halo{fill:var(--paper);stroke:var(--branch);stroke-width:1;transition:stroke-width .2s,fill .2s}#skill-trunk .node:hover .halo,#skill-trunk .node:focus-visible .halo{stroke:var(--core);stroke-width:3;fill:var(--leaf)}#skill-trunk .node.active .halo{stroke:var(--core);stroke-width:2}#skill-trunk .orb{fill:var(--core)}#skill-trunk .caption{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);text-align:center;color:var(--quiet);font-size:12px;min-height:22px;margin-top:4px}#skill-trunk .ground{stroke:var(--branch);opacity:.35;fill:none;stroke-width:1}#skill-trunk .category{font-size:11px;fill:var(--quiet);letter-spacing:3px}@media(max-width:480px){#skill-trunk{padding:22px 8px 14px}#skill-trunk .top span{display:none}#skill-trunk text{font-size:18px}#skill-trunk .small{font-size:14px}#skill-trunk .category{font-size:15px}#skill-trunk .core-text{font-size:27px}}
#skill-trunk .node:focus-visible .label-bg{stroke:var(--core);stroke-width:1}#skill-trunk .node:hover text{fill:var(--ink)}
#skill-trunk .right-vein{stroke:var(--warm)}
#skill-trunk .leaf-shape:nth-of-type(3n){fill:light-dark(#dbe6cc,#46553a)}
#skill-trunk .warm-leaf:nth-of-type(3n){fill:light-dark(#e7be99,#704b32)}
#skill-trunk .category-left{fill:var(--core)}
#skill-trunk .category-right{fill:var(--warm)}
html[data-theme="dark"] #skill-trunk{color-scheme:dark;}
</style>

<svg viewBox="0 0 720 620" role="img" aria-label="T型技能树：粗主干为Java与Agent必备技能，细枝叶为技术扩展与通用能力。">


<!-- A tapered trunk splits into a broad T-shaped canopy. -->
<path class="trunk" d="M339 535 C348 451 345 357 347 270 C349 227 325 198 270 181 C218 166 156 167 106 151 C187 160 284 158 330 191 C345 201 355 215 360 227 C365 215 375 201 390 191 C436 158 533 160 614 151 C564 167 502 166 450 181 C395 198 371 227 373 270 C375 357 372 451 381 535 Z"/>
<path class="branch" d="M360 535 C361 425 359 331 360 251 C356 200 309 178 254 170 C193 162 143 163 93 141"/>
<path class="branch" d="M360 251 C364 200 411 178 466 170 C527 162 577 163 627 141"/>
<!-- Left branches -->
<path class="branch" d="M276 174 C240 159 221 136 206 107 M218 165 C179 187 155 203 121 216 M157 159 C131 135 110 115 82 99 M310 188 C278 215 253 229 220 244"/>
<!-- Right branches -->
<path class="branch" d="M444 174 C480 159 499 136 514 107 M502 165 C541 187 565 203 599 216 M563 159 C589 135 610 115 638 99 M410 188 C442 215 467 229 500 244"/>
<!-- Leaves, not cards -->
<path class="leaf-shape" d="M205 112 Q164 93 179 61 Q214 66 205 112Z"/>
<path class="vein" d="M205 112 Q192 88 179 61"/>
<path class="leaf-shape" d="M116 217 Q76 215 71 184 Q103 176 116 217Z"/>
<path class="vein" d="M116 217 L71 184"/>
<path class="leaf-shape" d="M80 99 Q48 95 51 62 Q84 65 80 99Z"/>
<path class="leaf-shape" d="M219 244 Q182 255 173 228 Q201 210 219 244Z"/>
<path class="warm-leaf" d="M515 112 Q556 93 541 61 Q506 66 515 112Z"/>
<path class="vein right-vein" d="M515 112 Q528 88 541 61"/>
<path class="warm-leaf" d="M604 217 Q644 215 649 184 Q617 176 604 217Z"/>
<path class="warm-leaf" d="M640 99 Q672 95 669 62 Q636 65 640 99Z"/>
<path class="warm-leaf" d="M501 244 Q538 255 547 228 Q519 210 501 244Z"/>
<!-- Small leaves follow the natural direction of each branch. -->
<path class="branch" d="M151 158 Q150 138 158 126 M258 170 Q258 147 269 130 M477 168 Q471 143 478 123 M571 157 Q564 140 570 125 M329 208 Q324 230 306 242 M390 204 Q394 229 414 239"/>
<path class="leaf-shape" d="M158 126 Q135 122 143 104 Q163 107 158 126Z"/>
<path class="leaf-shape" d="M269 130 Q248 121 260 103 Q280 114 269 130Z"/>
<path class="leaf-shape" d="M306 242 Q280 236 288 218 Q309 221 306 242Z"/>
<path class="warm-leaf" d="M478 123 Q489 98 507 103 Q508 124 478 123Z"/>
<path class="warm-leaf" d="M570 125 Q573 105 592 108 Q594 127 570 125Z"/>
<path class="warm-leaf" d="M414 239 Q425 218 445 222 Q442 245 414 239Z"/>
<path class="vein" d="M143 104 L158 126 M260 103 L269 130 M288 218 L306 242"/>
<path class="vein right-vein" d="M478 123 L507 103 M570 125 L592 108 M414 239 L445 222 M604 217 L649 184 M640 99 L669 62 M501 244 L547 228"/>
<!-- Tiny organic buds -->
<circle cx="93" cy="141" r="3" fill="var(--core)"/><circle cx="627" cy="141" r="3" fill="var(--warm)"/>
<circle cx="121" cy="216" r="3" fill="var(--core)"/><circle cx="599" cy="216" r="3" fill="var(--warm)"/>
<circle cx="220" cy="244" r="3" fill="var(--core)"/><circle cx="500" cy="244" r="3" fill="var(--warm)"/>
<!-- Sparse labels at the branch tips -->
<text x="212" y="49" text-anchor="middle">前端</text>
<text x="61" y="45" text-anchor="middle">安卓 / iOS</text>
<text x="78" y="246" text-anchor="middle">C++</text>
<text x="210" y="279" text-anchor="middle">Python</text>
<text x="522" y="50" text-anchor="middle">沟通</text>
<text x="666" y="48" text-anchor="middle">责任心</text>
<text x="642" y="246" text-anchor="middle">适应力</text>
<text x="510" y="279" text-anchor="middle">执行力</text>
<text class="category category-left" x="152" y="323" text-anchor="middle">技术扩展</text>
<text class="category category-right" x="568" y="323" text-anchor="middle">通用能力</text>
<!-- Core nodes: the vertical stem of the T -->
<g class="node">
<rect class="label-bg" x="299" y="297" width="122" height="38" rx="2" fill="var(--paper)"/>
<text class="core-text" x="360" y="325" text-anchor="middle">Java 开发</text>
</g>
<g class="node">
<rect class="label-bg" x="294" y="425" width="132" height="38" rx="2" fill="var(--paper)"/>
<text class="core-text" x="360" y="453" text-anchor="middle">Agent 开发</text>
</g>
<!-- Visible roots ground the whole composition -->
<path class="branch" d="M360 503 C361 535 351 548 330 558 C314 566 303 570 291 582 M358 531 C335 539 306 540 282 552 M362 531 C385 539 414 540 438 552 M360 528 C360 552 363 572 360 588 M363 547 C380 558 392 563 403 580"/>
<path class="ground" d="M228 552 Q360 570 492 552"/>


</svg>


</div>


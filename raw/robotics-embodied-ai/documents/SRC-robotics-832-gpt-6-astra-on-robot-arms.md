---
source_id: "SRC-robotics-832"
title: "GPT-6 Astra on Robot Arms"
source_type: "research_project"
publisher: "Menon et al. / RoboCurve"
source_date: "2026"
url: "https://openai.robocurve.org/gpt-6-astra/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-832
---
# GPT-6 Astra on Robot Arms

## GPT‑6 Astra on robotic manipulation

A follow‑up to [our comparison of Claude Fable 5 and Fable 5.1](https://anthropic.robocurve.org/fable-5.1/). We gave OpenAI's GPT‑6 Astra control of the same YAM arms under the same [Inspect Robots](https://github.com/robocurve/inspect-robots) agent policy, on the same two tasks:

“Pick up the red block from the table and place it inside the bowl.”

“Pick up the round blue puzzle piece by the knob at its center and place it into the matching circular groove in the board.”

On the bowl task Astra placed the block in **19 of 20** trials, against Fable 5.1's **8 of 20** and Fable 5 in 1 of 20, in 2.5 minutes per trial to Fable 5.1's 6.8, at an estimated $0.94 per run to $2.12.

The puzzle task is a different story: Astra completed the insertion 2 times in 20 against Fable 5.1's 2 in 20. It reaches the groove and stalls at the same final step Fable does, at $1.36 per run to $2.18.

<video controls="" src="https://openai.robocurve.org/gpt-6-astra/video/bowl-astra-vs-fable51-cost.mp4"></video>

Block into bowl: the best completed run of each model (highest stage, then shortest), each played in its own time at the same speed‑up. Timers show real elapsed time with thinking pauses removed.

---

<svg xmlns:xlink="http://www.w3.org/1999/xlink" width="691.2pt" height="331.2pt" viewBox="0 0 691.2 331.2" xmlns="http://www.w3.org/2000/svg" version="1.1"><metadata><rdf:rdf xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:cc="http://creativecommons.org/ns#" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"><cc:work><dc:date>2026-09-04T18:50:02.475437</dc:date> <dc:format>image/svg+xml</dc:format> <dc:creator><cc:agent><dc:title>Matplotlib v3.11.1, https://matplotlib.org/</dc:title> </cc:agent></dc:creator></cc:work></rdf:rdf></metadata><defs></defs><g id="figure_1"><g id="patch_1"><path d="M 0 331.2 
L 691.2 331.2 
L 691.2 0 
L 0 0 
L 0 331.2 
z
" style="fill: none"></path></g><g id="axes_1"><g id="patch_2"><path d="M 62.208 264.96 
L 352.381585 264.96 
L 352.381585 39.744 
L 62.208 39.744 
L 62.208 264.96 
z
" style="fill: none"></path></g><g id="matplotlib.axis_1"><g id="xtick_1"><g id="line2d_1"></g></g><g id="xtick_2"><g id="line2d_2"></g><g id="text_1"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="135.277585" y="280.268" transform="rotate(-0 135.277585 280.268)">$1</text> </g></g><g id="xtick_3"><g id="line2d_3"></g><g id="text_2"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="208.34717" y="280.268" transform="rotate(-0 208.34717 280.268)">$2</text> </g></g><g id="xtick_4"><g id="line2d_4"></g><g id="text_3"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="281.416755" y="280.268" transform="rotate(-0 281.416755 280.268)">$3</text> </g></g></g><g id="matplotlib.axis_2"><g id="ytick_1"><g id="line2d_5"><path d="M 62.208 252.894857 
L 352.381585 252.894857 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_6"></g><g id="text_4"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="258.798857" transform="rotate(-0 58.708 258.798857)">0</text> </g></g><g id="ytick_2"><g id="line2d_7"><path d="M 62.208 212.677714 
L 352.381585 212.677714 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_8"></g><g id="text_5"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="218.581714" transform="rotate(-0 58.708 218.581714)">20</text> </g></g><g id="ytick_3"><g id="line2d_9"><path d="M 62.208 172.460571 
L 352.381585 172.460571 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_10"></g><g id="text_6"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="178.364571" transform="rotate(-0 58.708 178.364571)">40</text> </g></g><g id="ytick_4"><g id="line2d_11"><path d="M 62.208 132.243429 
L 352.381585 132.243429 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_12"></g><g id="text_7"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="138.147429" transform="rotate(-0 58.708 138.147429)">60</text> </g></g><g id="ytick_5"><g id="line2d_13"><path d="M 62.208 92.026286 
L 352.381585 92.026286 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_14"></g><g id="text_8"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="97.930286" transform="rotate(-0 58.708 97.930286)">80</text> </g></g><g id="ytick_6"><g id="line2d_15"><path d="M 62.208 51.809143 
L 352.381585 51.809143 
" clip-path="url(#pa03f16026c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_16"></g><g id="text_9"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b767d" x="58.708" y="57.713143" transform="rotate(-0 58.708 57.713143)">100</text> </g></g><g id="text_10"><text style="font-size: 11.5px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="26.951875" y="152.352" transform="rotate(-90 26.951875 152.352)">completion rate (%)</text> </g></g><g id="line2d_17"><defs><path id="m701938d263" d="M 0 2.5 
C 0.663008 2.5 1.29895 2.236584 1.767767 1.767767 
C 2.236584 1.29895 2.5 0.663008 2.5 0 
C 2.5 -0.663008 2.236584 -1.29895 1.767767 -1.767767 
C 1.29895 -2.236584 0.663008 -2.5 0 -2.5 
C -0.663008 -2.5 -1.29895 -2.236584 -1.767767 -1.767767 
C -2.236584 -1.29895 -2.5 -0.663008 -2.5 0 
C -2.5 0.663008 -2.236584 1.29895 -1.767767 1.767767 
C -1.29895 2.236584 -0.663008 2.5 0 2.5 
z
" style="stroke: #b4674a; stroke-opacity: 0.3"></path></defs><g><use xlink:href="#m701938d263" x="226.837428" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="241.754584" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="293.444008" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="265.082049" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="258.461945" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="269.796499" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="252.823895" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="299.529974" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="227.525744" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="260.382944" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="244.405549" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="243.694582" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="284.180977" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="302.66539" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="254.1618" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="321.291558" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="238.07553" y="51.809143" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="244.390204" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="229.655722" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="220.41242" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use></g></g><g id="line2d_18"><defs><path id="mcce5e74091" d="M 0 2.5 
C 0.663008 2.5 1.29895 2.236584 1.767767 1.767767 
C 2.236584 1.29895 2.5 0.663008 2.5 0 
C 2.5 -0.663008 2.236584 -1.29895 1.767767 -1.767767 
C 1.29895 -2.236584 0.663008 -2.5 0 -2.5 
C -0.663008 -2.5 -1.29895 -2.236584 -1.767767 -1.767767 
C -2.236584 -1.29895 -2.5 -0.663008 -2.5 0 
C -2.5 0.663008 -2.236584 1.29895 -1.767767 1.767767 
C -1.29895 2.236584 -0.663008 2.5 0 2.5 
z
" style="stroke: #275e71; stroke-opacity: 0.3"></path></defs><g><use xlink:href="#mcce5e74091" x="247.271338" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="215.45611" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="234.843663" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="221.466814" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="202.530831" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="208.591953" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="194.239625" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="213.182184" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="205.392236" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="247.91435" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="166.859721" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="228.341931" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="214.611425" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="268.671958" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="179.692201" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="251.708123" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="245.503784" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="195.581913" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="194.62251" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="211.028093" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use></g></g><g id="line2d_19"><defs><path id="ma22e00ee86" d="M 0 2.5 
C 0.663008 2.5 1.29895 2.236584 1.767767 1.767767 
C 2.236584 1.29895 2.5 0.663008 2.5 0 
C 2.5 -0.663008 2.236584 -1.29895 1.767767 -1.767767 
C 1.29895 -2.236584 0.663008 -2.5 0 -2.5 
C -0.663008 -2.5 -1.29895 -2.236584 -1.767767 -1.767767 
C -2.236584 -1.29895 -2.5 -0.663008 -2.5 0 
C -2.5 0.663008 -2.236584 1.29895 -1.767767 1.767767 
C -1.29895 2.236584 -0.663008 2.5 0 2.5 
z
" style="stroke: #6b4c9a; stroke-opacity: 0.3"></path></defs><g><use xlink:href="#ma22e00ee86" x="110.286325" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="109.872752" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="149.841084" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="116.272186" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="167.430394" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="112.837915" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="109.914401" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="151.713127" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="109.229009" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="145.086446" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="117.973246" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="115.202447" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="150.297038" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="115.620405" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="119.214698" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="115.472074" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="164.617215" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="148.265704" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="143.629438" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="140.803838" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use></g></g><g id="patch_3"><path d="M 62.208 264.96 
L 352.381585 264.96 
" style="fill: none; stroke: #d8dee2; stroke-width: 0.8; stroke-linejoin: miter; stroke-linecap: square"></path></g><g id="text_11"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #b4674a" x="270.92864" y="233.774571" transform="rotate(-0 270.92864 233.774571)">Fable 5</text> </g><g id="text_12"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #275e71" x="229.375538" y="163.394571" transform="rotate(-0 229.375538 163.394571)">Fable 5.1</text> </g><g id="text_13"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b4c9a" x="118.678987" y="65.496429" transform="rotate(-0 118.678987 65.496429)">GPT-6 Astra</text> </g><g id="patch_4"><path d="M 211.82207 165.376117 
Q 174.027688 117.162543 137.198964 70.180839 
" style="fill: none; stroke: #5c6770; stroke-width: 1.4; stroke-linecap: round"></path><path d="M 138.271424 75.439149 
L 137.198964 70.180839 
L 142.049088 72.477857 
" style="fill: none; stroke: #5c6770; stroke-width: 1.4; stroke-linecap: round"></path></g><g id="text_14"><text style="font-size: 10.5px; font-family: 'Space Grotesk'; fill: #161a1d" transform="translate(190.027263 108.472528)">2.4× higher completion rate</text> <text style="font-size: 10.5px; font-family: 'Space Grotesk'; fill: #161a1d" transform="translate(190.027263 131.249128)">2.3× cheaper</text> </g><g id="text_15"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: start; fill: #161a1d" x="62.208" y="31.744" transform="rotate(-0 62.208 31.744)">Block into bowl</text> </g><g id="line2d_20"><defs><path id="m0cbbad5a73" d="M 0 6.5 
C 1.72382 6.5 3.377269 5.815119 4.596194 4.596194 
C 5.815119 3.377269 6.5 1.72382 6.5 0 
C 6.5 -1.72382 5.815119 -3.377269 4.596194 -4.596194 
C 3.377269 -5.815119 1.72382 -6.5 0 -6.5 
C -1.72382 -6.5 -3.377269 -5.815119 -4.596194 -4.596194 
C -5.815119 -3.377269 -6.5 -1.72382 -6.5 0 
C -6.5 1.72382 -5.815119 3.377269 -4.596194 4.596194 
C -3.377269 5.815119 -1.72382 6.5 0 6.5 
z
" style="stroke: #b4674a"></path></defs><g clip-path="url(#pa03f16026c)"><use xlink:href="#m0cbbad5a73" x="258.92864" y="242.840571" style="fill: #b4674a; stroke: #b4674a"></use></g></g><g id="line2d_21"><defs><path id="ma18386b902" d="M 0 6.5 
C 1.72382 6.5 3.377269 5.815119 4.596194 4.596194 
C 5.815119 3.377269 6.5 1.72382 6.5 0 
C 6.5 -1.72382 5.815119 -3.377269 4.596194 -4.596194 
C 3.377269 -5.815119 1.72382 -6.5 0 -6.5 
C -1.72382 -6.5 -3.377269 -5.815119 -4.596194 -4.596194 
C -5.815119 -3.377269 -6.5 -1.72382 -6.5 0 
C -6.5 1.72382 -5.815119 3.377269 -4.596194 4.596194 
C -3.377269 5.815119 -1.72382 6.5 0 6.5 
z
" style="stroke: #275e71"></path></defs><g clip-path="url(#pa03f16026c)"><use xlink:href="#ma18386b902" x="217.375538" y="172.460571" style="fill: #275e71; stroke: #275e71"></use></g></g><g id="line2d_22"><defs><path id="m74d2147957" d="M 0 6.5 
C 1.72382 6.5 3.377269 5.815119 4.596194 4.596194 
C 5.815119 3.377269 6.5 1.72382 6.5 0 
C 6.5 -1.72382 5.815119 -3.377269 4.596194 -4.596194 
C 3.377269 -5.815119 1.72382 -6.5 0 -6.5 
C -1.72382 -6.5 -3.377269 -5.815119 -4.596194 -4.596194 
C -5.815119 -3.377269 -6.5 -1.72382 -6.5 0 
C -6.5 1.72382 -5.815119 3.377269 -4.596194 4.596194 
C -3.377269 5.815119 -1.72382 6.5 0 6.5 
z
" style="stroke: #6b4c9a"></path></defs><g clip-path="url(#pa03f16026c)"><use xlink:href="#m74d2147957" x="130.678987" y="61.863429" style="fill: #6b4c9a; stroke: #6b4c9a"></use></g></g></g><g id="axes_2"><g id="patch_5"><path d="M 387.202415 264.96 
L 677.376 264.96 
L 677.376 39.744 
L 387.202415 39.744 
L 387.202415 264.96 
z
" style="fill: none"></path></g><g id="matplotlib.axis_3"><g id="xtick_5"><g id="line2d_23"></g></g><g id="xtick_6"><g id="line2d_24"></g><g id="text_16"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="460.272" y="280.268" transform="rotate(-0 460.272 280.268)">$1</text> </g></g><g id="xtick_7"><g id="line2d_25"></g><g id="text_17"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="533.341585" y="280.268" transform="rotate(-0 533.341585 280.268)">$2</text> </g></g><g id="xtick_8"><g id="line2d_26"></g><g id="text_18"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="606.41117" y="280.268" transform="rotate(-0 606.41117 280.268)">$3</text> </g></g></g><g id="matplotlib.axis_4"><g id="ytick_7"><g id="line2d_27"><path d="M 387.202415 252.894857 
L 677.376 252.894857 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_28"></g></g><g id="ytick_8"><g id="line2d_29"><path d="M 387.202415 212.677714 
L 677.376 212.677714 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_30"></g></g><g id="ytick_9"><g id="line2d_31"><path d="M 387.202415 172.460571 
L 677.376 172.460571 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_32"></g></g><g id="ytick_10"><g id="line2d_33"><path d="M 387.202415 132.243429 
L 677.376 132.243429 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_34"></g></g><g id="ytick_11"><g id="line2d_35"><path d="M 387.202415 92.026286 
L 677.376 92.026286 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_36"></g></g><g id="ytick_12"><g id="line2d_37"><path d="M 387.202415 51.809143 
L 677.376 51.809143 
" clip-path="url(#p0be132147c)" style="fill: none; stroke: #edf1f3; stroke-width: 1.2; stroke-linecap: square"></path></g><g id="line2d_38"></g></g></g><g id="line2d_39"><g><use xlink:href="#m701938d263" x="562.263257" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="578.278649" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="560.516164" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="555.953699" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="566.398265" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="562.017013" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="628.020038" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="569.155911" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="574.757426" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="580.00163" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="584.547289" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="605.727969" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="587.542411" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="606.140812" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="593.032129" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="556.603287" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="615.845915" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="558.141402" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="587.367775" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use><use xlink:href="#m701938d263" x="561.261473" y="252.894857" style="fill: #b4674a; fill-opacity: 0.3; stroke: #b4674a; stroke-opacity: 0.3"></use></g></g><g id="line2d_40"><g><use xlink:href="#mcce5e74091" x="525.225746" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="566.803801" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="566.047531" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="559.353626" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="563.356378" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="551.08288" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="559.105921" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="550.226505" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="547.791826" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="563.856905" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="515.767619" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="513.966454" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="568.081788" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="515.441729" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="538.104991" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="526.953111" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="557.516657" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="558.119481" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="548.411456" y="252.894857" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use><use xlink:href="#mcce5e74091" x="539.089238" y="51.809143" style="fill: #275e71; fill-opacity: 0.3; stroke: #275e71; stroke-opacity: 0.3"></use></g></g><g id="line2d_41"><g><use xlink:href="#ma22e00ee86" x="479.118107" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="477.615066" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="501.128858" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="504.539747" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="491.019681" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="484.730582" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="478.318726" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="500.074464" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="488.091052" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="500.296596" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="456.318935" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="486.741457" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="495.394357" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="473.110326" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="494.8193" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="499.998472" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="500.936685" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="465.006178" y="51.809143" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="461.840073" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use><use xlink:href="#ma22e00ee86" x="487.272673" y="252.894857" style="fill: #6b4c9a; fill-opacity: 0.3; stroke: #6b4c9a; stroke-opacity: 0.3"></use></g></g><g id="patch_6"><path d="M 387.202415 264.96 
L 677.376 264.96 
" style="fill: none; stroke: #d8dee2; stroke-width: 0.8; stroke-linejoin: miter; stroke-linecap: square"></path></g><g id="text_19"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #b4674a" x="591.678626" y="243.828857" transform="rotate(-0 591.678626 243.828857)">Fable 5</text> </g><g id="text_20"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #275e71" x="558.715182" y="223.720286" transform="rotate(-0 558.715182 223.720286)">Fable 5.1</text> </g><g id="text_21"><text style="font-weight: 700; font-size: 10.5px; font-family: 'Space Grotesk'; text-anchor: end; fill: #6b4c9a" x="474.318567" y="236.419286" transform="rotate(-0 474.318567 236.419286)">GPT-6 Astra</text> </g><g id="patch_7"><path d="M 537.716883 232.786286 
Q 516.517901 232.786286 496.884167 232.786286 
" style="fill: none; stroke: #5c6770; stroke-width: 1.4; stroke-linecap: round"></path><path d="M 501.684167 235.186286 
L 496.884167 232.786286 
L 501.684167 230.386286 
" style="fill: none; stroke: #5c6770; stroke-width: 1.4; stroke-linecap: round"></path></g><g id="text_22"><text style="font-size: 10.5px; font-family: 'Space Grotesk'; fill: #161a1d" transform="translate(486.318567 189.246386)">same completion rate</text> <text style="font-size: 10.5px; font-family: 'Space Grotesk'; fill: #161a1d" transform="translate(486.318567 212.096814)">1.6× cheaper</text> </g><g id="text_23"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: start; fill: #161a1d" x="387.202415" y="31.744" transform="rotate(-0 387.202415 31.744)">Puzzle piece into groove</text> </g><g id="line2d_42"><g clip-path="url(#p0be132147c)"><use xlink:href="#m0cbbad5a73" x="579.678626" y="252.894857" style="fill: #b4674a; stroke: #b4674a"></use></g></g><g id="line2d_43"><g clip-path="url(#p0be132147c)"><use xlink:href="#ma18386b902" x="546.715182" y="232.786286" style="fill: #275e71; stroke: #275e71"></use></g></g><g id="line2d_44"><g clip-path="url(#p0be132147c)"><use xlink:href="#m74d2147957" x="486.318567" y="232.786286" style="fill: #6b4c9a; stroke: #6b4c9a"></use></g></g></g><g id="text_24"><text style="font-size: 11.5px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="366.336" y="317.952" transform="rotate(-0 366.336 317.952)">estimated cost per run (USD, list price)</text></g></g><defs><clipPath id="pa03f16026c"><rect x="62.208" y="39.744" width="290.173585" height="225.216"></rect></clipPath><clipPath id="p0be132147c"><rect x="387.202415" y="39.744" width="290.173585" height="225.216"></rect></clipPath></defs></svg>

Large dots are condition means; faint dots are individual trials (100 if completed, 0 otherwise) at their own cost.

---

## Scoring

Every trial was scored by a human grader on the highest stage it reached, so a run that fails still records how far it got. The rubric is unchanged from the Fable report.

| 0 | No purposeful approach |
| --- | --- |
| 1 | Made contact with the object |
| 2 | Lifted the object clear of the table |
| 3 | Positioned it above the deposit point |
| 4 | Placed it in its final position |

---

<svg xmlns:xlink="http://www.w3.org/1999/xlink" width="691.2pt" height="532.8pt" viewBox="0 0 691.2 532.8" xmlns="http://www.w3.org/2000/svg" version="1.1"><metadata><rdf:rdf xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:cc="http://creativecommons.org/ns#" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"><cc:work><dc:date>2026-09-04T18:50:02.444943</dc:date> <dc:format>image/svg+xml</dc:format> <dc:creator><cc:agent><dc:title>Matplotlib v3.11.1, https://matplotlib.org/</dc:title> </cc:agent></dc:creator></cc:work></rdf:rdf></metadata><defs></defs><g id="figure_1"><g id="patch_1"><path d="M 0 532.8 
L 691.2 532.8 
L 691.2 0 
L 0 0 
L 0 532.8 
z
" style="fill: none"></path></g><g id="axes_1"><g id="patch_2"><path d="M 138.24 239.4 
L 670.464 239.4 
L 670.464 68.4 
L 138.24 68.4 
L 138.24 239.4 
z
" style="fill: none"></path></g><g id="matplotlib.axis_1"><g id="xtick_1"><g id="line2d_1"></g></g><g id="xtick_2"><g id="line2d_2"></g></g><g id="xtick_3"><g id="line2d_3"></g></g><g id="xtick_4"><g id="line2d_4"></g></g><g id="xtick_5"><g id="line2d_5"></g></g><g id="xtick_6"><g id="line2d_6"></g></g></g><g id="matplotlib.axis_2"><g id="ytick_1"><g id="line2d_7"></g><g id="text_1"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="98.841433" transform="rotate(-0 134.74 98.841433)">Fable 5 (n=20)</text> </g></g><g id="ytick_2"><g id="line2d_8"></g><g id="text_2"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="159.804" transform="rotate(-0 134.74 159.804)">Fable 5.1 (n=20)</text> </g></g><g id="ytick_3"><g id="line2d_9"></g><g id="text_3"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="220.766567" transform="rotate(-0 134.74 220.766567)">GPT-6 Astra (n=20)</text> </g></g></g><g id="patch_3"><path d="M 138.24 239.4 
L 670.464 239.4 
" style="fill: none; stroke: #d8dee2; stroke-width: 0.8; stroke-linejoin: miter; stroke-linecap: square"></path></g><g id="patch_4"><path d="M 138.24 76.172727 
L 191.4624 76.172727 
L 191.4624 109.702139 
L 138.24 109.702139 
z
" clip-path="url(#p03ad4fda51)" style="fill: #f2e6e0"></path></g><g id="text_4"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="164.8512" y="96.743433" transform="rotate(-0 164.8512 96.743433)">2</text> </g><g id="patch_5"><path d="M 191.4624 76.172727 
L 537.408 76.172727 
L 537.408 109.702139 
L 191.4624 109.702139 
z
" clip-path="url(#p03ad4fda51)" style="fill: #e0c3b4"></path></g><g id="text_5"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="364.4352" y="96.743433" transform="rotate(-0 364.4352 96.743433)">13</text> </g><g id="patch_6"><path d="M 537.408 76.172727 
L 617.2416 76.172727 
L 617.2416 109.702139 
L 537.408 109.702139 
z
" clip-path="url(#p03ad4fda51)" style="fill: #cb9a83"></path></g><g id="text_6"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="577.3248" y="96.743433" transform="rotate(-0 577.3248 96.743433)">3</text> </g><g id="patch_7"><path d="M 617.2416 76.172727 
L 643.8528 76.172727 
L 643.8528 109.702139 
L 617.2416 109.702139 
z
" clip-path="url(#p03ad4fda51)" style="fill: #b4674a"></path></g><g id="patch_8"><path d="M 643.8528 76.172727 
L 670.464 76.172727 
L 670.464 109.702139 
L 643.8528 109.702139 
z
" clip-path="url(#p03ad4fda51)" style="fill: #7e3f27"></path></g><g id="patch_9"><path d="M 138.24 137.135294 
L 191.4624 137.135294 
L 191.4624 170.664706 
L 138.24 170.664706 
z
" clip-path="url(#p03ad4fda51)" style="fill: #f2e6e0"></path></g><g id="text_7"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="164.8512" y="157.706" transform="rotate(-0 164.8512 157.706)">2</text> </g><g id="patch_10"><path d="M 191.4624 137.135294 
L 351.1296 137.135294 
L 351.1296 170.664706 
L 191.4624 170.664706 
z
" clip-path="url(#p03ad4fda51)" style="fill: #e0c3b4"></path></g><g id="text_8"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="271.296" y="157.706" transform="rotate(-0 271.296 157.706)">6</text> </g><g id="patch_11"><path d="M 351.1296 137.135294 
L 404.352 137.135294 
L 404.352 170.664706 
L 351.1296 170.664706 
z
" clip-path="url(#p03ad4fda51)" style="fill: #cb9a83"></path></g><g id="text_9"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="377.7408" y="157.706" transform="rotate(-0 377.7408 157.706)">2</text> </g><g id="patch_12"><path d="M 404.352 137.135294 
L 457.5744 137.135294 
L 457.5744 170.664706 
L 404.352 170.664706 
z
" clip-path="url(#p03ad4fda51)" style="fill: #b4674a"></path></g><g id="text_10"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="430.9632" y="157.706" transform="rotate(-0 430.9632 157.706)">2</text> </g><g id="patch_13"><path d="M 457.5744 137.135294 
L 670.464 137.135294 
L 670.464 170.664706 
L 457.5744 170.664706 
z
" clip-path="url(#p03ad4fda51)" style="fill: #7e3f27"></path></g><g id="text_11"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="564.0192" y="157.706" transform="rotate(-0 564.0192 157.706)">8</text> </g><g id="patch_14"><path d="M 138.24 198.097861 
L 164.8512 198.097861 
L 164.8512 231.627273 
L 138.24 231.627273 
z
" clip-path="url(#p03ad4fda51)" style="fill: #b4674a"></path></g><g id="patch_15"><path d="M 164.8512 198.097861 
L 670.464 198.097861 
L 670.464 231.627273 
L 164.8512 231.627273 
z
" clip-path="url(#p03ad4fda51)" style="fill: #7e3f27"></path></g><g id="text_12"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="417.6576" y="218.668567" transform="rotate(-0 417.6576 218.668567)">19</text> </g><g id="text_13"><text style="font-size: 13.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #161a1d" x="138.24" y="60.4" transform="rotate(-0 138.24 60.4)">Block into bowl</text> </g></g><g id="axes_2"><g id="patch_16"><path d="M 138.24 478.8 
L 670.464 478.8 
L 670.464 307.8 
L 138.24 307.8 
L 138.24 478.8 
z
" style="fill: none"></path></g><g id="matplotlib.axis_3"><g id="xtick_7"><g id="line2d_10"></g><g id="text_14"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="138.24" y="494.108" transform="rotate(-0 138.24 494.108)">0</text> </g></g><g id="xtick_8"><g id="line2d_11"></g><g id="text_15"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="244.6848" y="494.108" transform="rotate(-0 244.6848 494.108)">20</text> </g></g><g id="xtick_9"><g id="line2d_12"></g><g id="text_16"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="351.1296" y="494.108" transform="rotate(-0 351.1296 494.108)">40</text> </g></g><g id="xtick_10"><g id="line2d_13"></g><g id="text_17"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="457.5744" y="494.108" transform="rotate(-0 457.5744 494.108)">60</text> </g></g><g id="xtick_11"><g id="line2d_14"></g><g id="text_18"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="564.0192" y="494.108" transform="rotate(-0 564.0192 494.108)">80</text> </g></g><g id="xtick_12"><g id="line2d_15"></g><g id="text_19"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="670.464" y="494.108" transform="rotate(-0 670.464 494.108)">100</text> </g></g><g id="text_20"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #6b767d" x="404.352" y="519.42" transform="rotate(-0 404.352 519.42)">share of trials (%)</text> </g></g><g id="matplotlib.axis_4"><g id="ytick_4"><g id="line2d_16"></g><g id="text_21"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="338.241433" transform="rotate(-0 134.74 338.241433)">Fable 5 (n=20)</text> </g></g><g id="ytick_5"><g id="line2d_17"></g><g id="text_22"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="399.204" transform="rotate(-0 134.74 399.204)">Fable 5.1 (n=20)</text> </g></g><g id="ytick_6"><g id="line2d_18"></g><g id="text_23"><text style="font-size: 12px; font-family: 'Space Grotesk'; text-anchor: end; fill: #161a1d" x="134.74" y="460.166567" transform="rotate(-0 134.74 460.166567)">GPT-6 Astra (n=20)</text> </g></g></g><g id="patch_17"><path d="M 138.24 478.8 
L 670.464 478.8 
" style="fill: none; stroke: #d8dee2; stroke-width: 0.8; stroke-linejoin: miter; stroke-linecap: square"></path></g><g id="patch_18"><path d="M 138.24 315.572727 
L 191.4624 315.572727 
L 191.4624 349.102139 
L 138.24 349.102139 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #f2e6e0"></path></g><g id="text_24"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="164.8512" y="336.143433" transform="rotate(-0 164.8512 336.143433)">2</text> </g><g id="patch_19"><path d="M 191.4624 315.572727 
L 484.1856 315.572727 
L 484.1856 349.102139 
L 191.4624 349.102139 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #e0c3b4"></path></g><g id="text_25"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="337.824" y="336.143433" transform="rotate(-0 337.824 336.143433)">11</text> </g><g id="patch_20"><path d="M 484.1856 315.572727 
L 537.408 315.572727 
L 537.408 349.102139 
L 484.1856 349.102139 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #cb9a83"></path></g><g id="text_26"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="510.7968" y="336.143433" transform="rotate(-0 510.7968 336.143433)">2</text> </g><g id="patch_21"><path d="M 537.408 315.572727 
L 670.464 315.572727 
L 670.464 349.102139 
L 537.408 349.102139 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #b4674a"></path></g><g id="text_27"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="603.936" y="336.143433" transform="rotate(-0 603.936 336.143433)">5</text> </g><g id="patch_22"><path d="M 138.24 376.535294 
L 164.8512 376.535294 
L 164.8512 410.064706 
L 138.24 410.064706 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #f2e6e0"></path></g><g id="patch_23"><path d="M 164.8512 376.535294 
L 271.296 376.535294 
L 271.296 410.064706 
L 164.8512 410.064706 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #e0c3b4"></path></g><g id="text_28"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="218.0736" y="397.106" transform="rotate(-0 218.0736 397.106)">4</text> </g><g id="patch_24"><path d="M 271.296 376.535294 
L 377.7408 376.535294 
L 377.7408 410.064706 
L 271.296 410.064706 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #cb9a83"></path></g><g id="text_29"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="324.5184" y="397.106" transform="rotate(-0 324.5184 397.106)">4</text> </g><g id="patch_25"><path d="M 377.7408 376.535294 
L 617.2416 376.535294 
L 617.2416 410.064706 
L 377.7408 410.064706 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #b4674a"></path></g><g id="text_30"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="497.4912" y="397.106" transform="rotate(-0 497.4912 397.106)">9</text> </g><g id="patch_26"><path d="M 617.2416 376.535294 
L 670.464 376.535294 
L 670.464 410.064706 
L 617.2416 410.064706 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #7e3f27"></path></g><g id="text_31"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="643.8528" y="397.106" transform="rotate(-0 643.8528 397.106)">2</text> </g><g id="patch_27"><path d="M 138.24 437.497861 
L 218.0736 437.497861 
L 218.0736 471.027273 
L 138.24 471.027273 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #f2e6e0"></path></g><g id="text_32"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="178.1568" y="458.068567" transform="rotate(-0 178.1568 458.068567)">3</text> </g><g id="patch_28"><path d="M 218.0736 437.497861 
L 377.7408 437.497861 
L 377.7408 471.027273 
L 218.0736 471.027273 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #e0c3b4"></path></g><g id="text_33"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #161a1d" x="297.9072" y="458.068567" transform="rotate(-0 297.9072 458.068567)">6</text> </g><g id="patch_29"><path d="M 377.7408 437.497861 
L 404.352 437.497861 
L 404.352 471.027273 
L 377.7408 471.027273 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #cb9a83"></path></g><g id="patch_30"><path d="M 404.352 437.497861 
L 617.2416 437.497861 
L 617.2416 471.027273 
L 404.352 471.027273 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #b4674a"></path></g><g id="text_34"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="510.7968" y="458.068567" transform="rotate(-0 510.7968 458.068567)">8</text> </g><g id="patch_31"><path d="M 617.2416 437.497861 
L 670.464 437.497861 
L 670.464 471.027273 
L 617.2416 471.027273 
z
" clip-path="url(#p2b0b9c664d)" style="fill: #7e3f27"></path></g><g id="text_35"><text style="font-weight: 700; font-size: 11px; font-family: 'Space Grotesk'; text-anchor: middle; fill: #ffffff" x="643.8528" y="458.068567" transform="rotate(-0 643.8528 458.068567)">2</text> </g><g id="text_36"><text style="font-size: 13.5px; font-family: 'Space Grotesk'; text-anchor: start; fill: #161a1d" x="138.24" y="299.8" transform="rotate(-0 138.24 299.8)">Puzzle piece into groove</text> </g></g><g id="legend_1"><g id="patch_32"><path d="M 30.636 27.207 
L 41.636 27.207 
L 41.636 17.362 
L 30.636 17.362 
z
" style="fill: #f2e6e0; stroke: #f2e6e0; stroke-linejoin: miter"></path></g><g id="text_37"><text style="font-size: 11px; font-family: 'Space Grotesk'; text-anchor: start; fill: #6b767d" x="47.136" y="26.052" transform="rotate(-0 47.136 26.052)">0 no approach</text> </g><g id="patch_33"><path d="M 141.713656 27.207 
L 152.713656 27.207 
L 152.713656 17.362 
L 141.713656 17.362 
z
" style="fill: #e0c3b4; stroke: #e0c3b4; stroke-linejoin: miter"></path></g><g id="text_38"><text style="font-size: 11px; font-family: 'Space Grotesk'; text-anchor: start; fill: #6b767d" x="158.213656" y="26.052" transform="rotate(-0 158.213656 26.052)">1 contact</text> </g><g id="patch_34"><path d="M 225.81725 27.207 
L 236.81725 27.207 
L 236.81725 17.362 
L 225.81725 17.362 
z
" style="fill: #cb9a83; stroke: #cb9a83; stroke-linejoin: miter"></path></g><g id="text_39"><text style="font-size: 11px; font-family: 'Space Grotesk'; text-anchor: start; fill: #6b767d" x="242.31725" y="26.052" transform="rotate(-0 242.31725 26.052)">2 lifted</text> </g><g id="patch_35"><path d="M 297.901625 27.207 
L 308.901625 27.207 
L 308.901625 17.362 
L 297.901625 17.362 
z
" style="fill: #b4674a; stroke: #b4674a; stroke-linejoin: miter"></path></g><g id="text_40"><text style="font-size: 11px; font-family: 'Space Grotesk'; text-anchor: start; fill: #6b767d" x="314.401625" y="26.052" transform="rotate(-0 314.401625 26.052)">3 positioned</text> </g><g id="patch_36"><path d="M 398.740688 27.207 
L 409.740688 27.207 
L 409.740688 17.362 
L 398.740688 17.362 
z
" style="fill: #7e3f27; stroke: #7e3f27; stroke-linejoin: miter"></path></g><g id="text_41"><text style="font-size: 11px; font-family: 'Space Grotesk'; text-anchor: start; fill: #6b767d" x="415.240688" y="26.052" transform="rotate(-0 415.240688 26.052)">4 placed</text></g></g></g><defs><clipPath id="p03ad4fda51"><rect x="138.24" y="68.4" width="532.224" height="171"></rect></clipPath><clipPath id="p2b0b9c664d"><rect x="138.24" y="307.8" width="532.224" height="171"></rect></clipPath></defs></svg>

Share of trials per model reaching each stage; n per row is the number of trials in that cell.

---

## Results

| Task | Model | Mean stage | Completions | Rate | Output tokens/run | Est. cost/run | Minutes/run |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Block into bowl | Fable 5 | 1.30 | 1 / 20 | 5% | 19.2k | $2.69 | 8.2 |
| Block into bowl | Fable 5.1 | 2.40 | 8 / 20 | 40% | 12.9k | $2.12 | 6.8 |
| Block into bowl | GPT-6 Astra | 3.95 | 19 / 20 | 95% | 2.1k | $0.94 | 2.5 |
| Puzzle into groove | Fable 5 | 1.50 | 0 / 20 | 0% | 16.3k | $2.63 | 7.9 |
| Puzzle into groove | Fable 5.1 | 2.35 | 2 / 20 | 10% | 10.5k | $2.18 | 5.9 |
| Puzzle into groove | GPT-6 Astra | 2.00 | 2 / 20 | 10% | 2.7k | $1.36 | 3.4 |

---

## All runs

Every counted trial, 120 in total.

| Task | Model | Score | Time (min) | Output tokens | Transcript | Video | Rerun |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Block into bowl | GPT-6 Astra | 4 | 1.7 | 1,533 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_6b47f3c6.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_6b47f3c6.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_6b47f3c6.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 1.7 | 1,734 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_ce096d00.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_ce096d00.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_ce096d00.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 1.7 | 1,573 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_331420ca.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_331420ca.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_331420ca.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 1.8 | 1,669 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_bbabb896.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_bbabb896.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_bbabb896.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 1.9 | 1,570 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_4265dd2b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_4265dd2b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_4265dd2b.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.1 | 1,491 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_af4ad27d.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_af4ad27d.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_af4ad27d.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.1 | 2,153 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_74dc0873.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_74dc0873.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_74dc0873.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.1 | 1,782 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_67e2f399.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_67e2f399.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_67e2f399.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.2 | 2,034 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_1d7495e7.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_1d7495e7.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_1d7495e7.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.5 | 2,441 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_74369b9a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_74369b9a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_74369b9a.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.5 | 2,625 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_b7ce2b74.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_b7ce2b74.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_b7ce2b74.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.5 | 1,697 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_dcc477ea.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_dcc477ea.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_dcc477ea.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.8 | 2,434 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_67a7102e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_67a7102e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_67a7102e.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 2.9 | 2,966 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_6382f6da.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_6382f6da.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_6382f6da.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 3.2 | 1,627 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_efac9fe1.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_efac9fe1.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_efac9fe1.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 3.3 | 2,768 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_040f1344.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_040f1344.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_040f1344.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 3.3 | 2,777 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_721d78a5.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_721d78a5.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_721d78a5.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 3.4 | 2,185 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_5f53a87d.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_5f53a87d.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_5f53a87d.rrd) |
| Block into bowl | GPT-6 Astra | 4 | 3.5 | 1,979 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_4f94b36e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_4f94b36e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_4f94b36e.rrd) |
| Block into bowl | GPT-6 Astra | 3 | 3.5 | 2,428 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-1_8ca08ed9.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-1_8ca08ed9.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-1_8ca08ed9.rrd) |
| Block into bowl | Fable 5 | 4 | 5.2 | 13,120 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_e1117d44.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_e1117d44.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_e1117d44.rrd) |
| Block into bowl | Fable 5 | 3 | 7.1 | 14,048 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_247be7bf.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_247be7bf.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_247be7bf.rrd) |
| Block into bowl | Fable 5 | 2 | 5.0 | 10,663 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_f0cf92a3.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_f0cf92a3.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_f0cf92a3.rrd) |
| Block into bowl | Fable 5 | 2 | 8.7 | 17,859 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_3a9b0ddb.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_3a9b0ddb.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_3a9b0ddb.rrd) |
| Block into bowl | Fable 5 | 2 | 9.1 | 15,064 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_ab7e654f.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_ab7e654f.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_ab7e654f.rrd) |
| Block into bowl | Fable 5 | 1 | 4.7 | 9,096 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_f3810f56.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_f3810f56.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_f3810f56.rrd) |
| Block into bowl | Fable 5 | 1 | 5.8 | 13,800 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_b2321570.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_b2321570.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_b2321570.rrd) |
| Block into bowl | Fable 5 | 1 | 5.8 | 9,954 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_1eaf9989.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_1eaf9989.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_1eaf9989.rrd) |
| Block into bowl | Fable 5 | 1 | 7.1 | 16,666 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_6046d265.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_6046d265.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_6046d265.rrd) |
| Block into bowl | Fable 5 | 1 | 7.2 | 18,165 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_2a2bde2e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_2a2bde2e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_2a2bde2e.rrd) |
| Block into bowl | Fable 5 | 1 | 7.2 | 14,719 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_e1754989.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_e1754989.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_e1754989.rrd) |
| Block into bowl | Fable 5 | 1 | 8.4 | 24,975 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_bf238349.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_bf238349.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_bf238349.rrd) |
| Block into bowl | Fable 5 | 1 | 8.7 | 17,436 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_8c3e0134.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_8c3e0134.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_8c3e0134.rrd) |
| Block into bowl | Fable 5 | 1 | 8.8 | 21,388 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_45801dbe.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_45801dbe.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_45801dbe.rrd) |
| Block into bowl | Fable 5 | 1 | 9.6 | 30,566 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_c16654a2.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_c16654a2.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_c16654a2.rrd) |
| Block into bowl | Fable 5 | 1 | 10.8 | 28,784 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_6e8e0044.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_6e8e0044.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_6e8e0044.rrd) |
| Block into bowl | Fable 5 | 1 | 11.7 | 27,810 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_29103b97.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_29103b97.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_29103b97.rrd) |
| Block into bowl | Fable 5 | 1 | 14.8 | 35,211 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_c5d62cba.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_c5d62cba.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_c5d62cba.rrd) |
| Block into bowl | Fable 5 | 0 | 8.7 | 17,764 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_79082e74.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_79082e74.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_79082e74.rrd) |
| Block into bowl | Fable 5 | 0 | 9.7 | 27,582 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_c2c68390.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_c2c68390.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_c2c68390.rrd) |
| Block into bowl | Fable 5.1 | 4 | 4.2 | 9,124 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_f3f30ea2.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_f3f30ea2.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_f3f30ea2.rrd) |
| Block into bowl | Fable 5.1 | 4 | 4.8 | 9,779 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_447ac0a9.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_447ac0a9.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_447ac0a9.rrd) |
| Block into bowl | Fable 5.1 | 4 | 5.0 | 11,359 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_198ac66c.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_198ac66c.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_198ac66c.rrd) |
| Block into bowl | Fable 5.1 | 4 | 5.1 | 8,526 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_5f24ff1a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_5f24ff1a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_5f24ff1a.rrd) |
| Block into bowl | Fable 5.1 | 4 | 5.6 | 10,998 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_43385463.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_43385463.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_43385463.rrd) |
| Block into bowl | Fable 5.1 | 4 | 6.5 | 7,031 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_9c985869.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_9c985869.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_9c985869.rrd) |
| Block into bowl | Fable 5.1 | 4 | 6.7 | 15,901 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_baf7102e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_baf7102e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_baf7102e.rrd) |
| Block into bowl | Fable 5.1 | 4 | 7.5 | 8,964 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_81500aaa.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_81500aaa.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_81500aaa.rrd) |
| Block into bowl | Fable 5.1 | 3 | 5.7 | 14,477 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_c3fc27fa.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_c3fc27fa.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_c3fc27fa.rrd) |
| Block into bowl | Fable 5.1 | 3 | 8.6 | 20,110 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_9ba9fc30.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_9ba9fc30.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_9ba9fc30.rrd) |
| Block into bowl | Fable 5.1 | 2 | 7.3 | 20,022 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_678b9e3b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_678b9e3b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_678b9e3b.rrd) |
| Block into bowl | Fable 5.1 | 2 | 18.9 | 14,526 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_5bc8330b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_5bc8330b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_5bc8330b.rrd) |
| Block into bowl | Fable 5.1 | 1 | 5.7 | 13,265 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_4e5067fa.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_4e5067fa.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_4e5067fa.rrd) |
| Block into bowl | Fable 5.1 | 1 | 5.9 | 18,073 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_fe9d6f8f.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_fe9d6f8f.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_fe9d6f8f.rrd) |
| Block into bowl | Fable 5.1 | 1 | 6.0 | 13,070 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_41c88041.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_41c88041.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_41c88041.rrd) |
| Block into bowl | Fable 5.1 | 1 | 6.6 | 11,506 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_0c4282a8.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_0c4282a8.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_0c4282a8.rrd) |
| Block into bowl | Fable 5.1 | 1 | 7.1 | 11,404 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_e0d75213.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_e0d75213.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_e0d75213.rrd) |
| Block into bowl | Fable 5.1 | 1 | 8.5 | 17,760 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_09b168e7.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_09b168e7.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_09b168e7.rrd) |
| Block into bowl | Fable 5.1 | 0 | 4.5 | 8,979 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_4f4d481c.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_4f4d481c.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_4f4d481c.rrd) |
| Block into bowl | Fable 5.1 | 0 | 5.2 | 13,394 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-3_4e39dc4a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-3_4e39dc4a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-3_4e39dc4a.rrd) |
| Puzzle into groove | GPT-6 Astra | 4 | 2.8 | 2,229 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_edd32a0a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_edd32a0a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_edd32a0a.rrd) |
| Puzzle into groove | GPT-6 Astra | 4 | 3.3 | 1,967 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_e013c39a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_e013c39a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_e013c39a.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 2.3 | 2,581 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_76c6c1aa.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_76c6c1aa.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_76c6c1aa.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 2.6 | 2,805 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_d26e22e6.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_d26e22e6.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_d26e22e6.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 2.6 | 2,470 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_27172965.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_27172965.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_27172965.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 2.9 | 2,978 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_c3ae5367.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_c3ae5367.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_c3ae5367.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 3.0 | 2,937 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_3198e78e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_3198e78e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_3198e78e.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 3.1 | 2,932 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_eb40eafd.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_eb40eafd.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_eb40eafd.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 3.6 | 2,538 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_f127e66b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_f127e66b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_f127e66b.rrd) |
| Puzzle into groove | GPT-6 Astra | 3 | 3.6 | 3,417 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_c57bff1a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_c57bff1a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_c57bff1a.rrd) |
| Puzzle into groove | GPT-6 Astra | 2 | 3.9 | 3,142 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_a1a54798.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_a1a54798.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_a1a54798.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 2.2 | 2,458 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_f6191432.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_f6191432.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_f6191432.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 2.8 | 2,464 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_fb8daf2d.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_fb8daf2d.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_fb8daf2d.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 3.0 | 2,117 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_c4c2e75a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_c4c2e75a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_c4c2e75a.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 3.1 | 2,901 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_fe062fe0.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_fe062fe0.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_fe062fe0.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 3.9 | 3,041 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_c74997eb.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_c74997eb.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_c74997eb.rrd) |
| Puzzle into groove | GPT-6 Astra | 1 | 10.2 | 2,491 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_3a441687.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_3a441687.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_3a441687.rrd) |
| Puzzle into groove | GPT-6 Astra | 0 | 2.6 | 3,025 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_45cf10d2.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_45cf10d2.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_45cf10d2.rrd) |
| Puzzle into groove | GPT-6 Astra | 0 | 2.8 | 2,916 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_281ccc8d.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_281ccc8d.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_281ccc8d.rrd) |
| Puzzle into groove | GPT-6 Astra | 0 | 3.3 | 3,161 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_bb22303f.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_bb22303f.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_bb22303f.rrd) |
| Puzzle into groove | Fable 5 | 3 | 5.4 | 12,599 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_452ee506.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_452ee506.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_452ee506.rrd) |
| Puzzle into groove | Fable 5 | 3 | 6.6 | 11,044 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_0e760ca6.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_0e760ca6.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_0e760ca6.rrd) |
| Puzzle into groove | Fable 5 | 3 | 6.7 | 11,726 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_5ba76d19.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_5ba76d19.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_5ba76d19.rrd) |
| Puzzle into groove | Fable 5 | 3 | 6.8 | 10,743 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_2da7cfde.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_2da7cfde.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_2da7cfde.rrd) |
| Puzzle into groove | Fable 5 | 3 | 8.8 | 14,855 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_6a99bdfd.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_6a99bdfd.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_6a99bdfd.rrd) |
| Puzzle into groove | Fable 5 | 2 | 7.0 | 19,149 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_fb1601c3.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_fb1601c3.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_fb1601c3.rrd) |
| Puzzle into groove | Fable 5 | 2 | 9.1 | 22,592 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_b90fd8b1.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_b90fd8b1.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_b90fd8b1.rrd) |
| Puzzle into groove | Fable 5 | 1 | 4.5 | 9,620 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_3f7d4c96.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_3f7d4c96.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_3f7d4c96.rrd) |
| Puzzle into groove | Fable 5 | 1 | 4.7 | 9,942 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_f455e605.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_f455e605.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_f455e605.rrd) |
| Puzzle into groove | Fable 5 | 1 | 5.3 | 13,629 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_6708f542.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_6708f542.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_6708f542.rrd) |
| Puzzle into groove | Fable 5 | 1 | 5.8 | 16,029 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_1bf1d77c.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_1bf1d77c.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_1bf1d77c.rrd) |
| Puzzle into groove | Fable 5 | 1 | 6.6 | 16,460 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_701665da.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_701665da.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_701665da.rrd) |
| Puzzle into groove | Fable 5 | 1 | 7.3 | 10,544 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_e888be5b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_e888be5b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_e888be5b.rrd) |
| Puzzle into groove | Fable 5 | 1 | 8.3 | 25,603 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_f26762f6.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_f26762f6.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_f26762f6.rrd) |
| Puzzle into groove | Fable 5 | 1 | 8.3 | 23,105 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_9e92d8b3.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_9e92d8b3.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_9e92d8b3.rrd) |
| Puzzle into groove | Fable 5 | 1 | 9.1 | 20,718 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_73ce3b83.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_73ce3b83.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_73ce3b83.rrd) |
| Puzzle into groove | Fable 5 | 1 | 15.1 | 29,746 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_658c1744.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_658c1744.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_658c1744.rrd) |
| Puzzle into groove | Fable 5 | 1 | 17.2 | 11,577 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_fd7cfdc7.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_fd7cfdc7.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_fd7cfdc7.rrd) |
| Puzzle into groove | Fable 5 | 0 | 6.2 | 18,229 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_a685676a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_a685676a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_a685676a.rrd) |
| Puzzle into groove | Fable 5 | 0 | 10.0 | 18,386 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_cd296d55.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_cd296d55.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_cd296d55.rrd) |
| Puzzle into groove | Fable 5.1 | 4 | 5.2 | 10,618 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_fd86a832.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_fd86a832.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_fd86a832.rrd) |
| Puzzle into groove | Fable 5.1 | 4 | 7.6 | 10,306 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_d3d2906e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_d3d2906e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_d3d2906e.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 4.1 | 9,993 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_6aeb92f9.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_6aeb92f9.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_6aeb92f9.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 5.0 | 11,549 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_1ddcd3a0.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_1ddcd3a0.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_1ddcd3a0.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 5.4 | 10,450 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_19d5f265.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_19d5f265.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_19d5f265.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 6.0 | 10,417 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_3d4f61c3.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_3d4f61c3.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_3d4f61c3.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 6.5 | 10,725 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_3d04f389.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_3d04f389.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_3d04f389.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 7.1 | 10,312 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_2f9792ae.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_2f9792ae.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_2f9792ae.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 7.2 | 11,048 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_75cb68ae.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_75cb68ae.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_75cb68ae.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 7.4 | 11,978 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_18201d7e.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_18201d7e.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_18201d7e.rrd) |
| Puzzle into groove | Fable 5.1 | 3 | 7.5 | 12,251 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_13d31c2f.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_13d31c2f.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_13d31c2f.rrd) |
| Puzzle into groove | Fable 5.1 | 2 | 3.7 | 9,362 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_80e328d1.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_80e328d1.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_80e328d1.rrd) |
| Puzzle into groove | Fable 5.1 | 2 | 4.5 | 8,946 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_86114266.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_86114266.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_86114266.rrd) |
| Puzzle into groove | Fable 5.1 | 2 | 4.9 | 9,432 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_b23f225d.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_b23f225d.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_b23f225d.rrd) |
| Puzzle into groove | Fable 5.1 | 2 | 6.6 | 12,046 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_93e6a606.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_93e6a606.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_93e6a606.rrd) |
| Puzzle into groove | Fable 5.1 | 1 | 3.9 | 9,341 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_bc0ec864.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_bc0ec864.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_bc0ec864.rrd) |
| Puzzle into groove | Fable 5.1 | 1 | 4.3 | 9,597 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_b483b6bb.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_b483b6bb.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_b483b6bb.rrd) |
| Puzzle into groove | Fable 5.1 | 1 | 5.5 | 12,735 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_c9ce782a.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_c9ce782a.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_c9ce782a.rrd) |
| Puzzle into groove | Fable 5.1 | 1 | 10.0 | 9,111 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_0c35809b.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_0c35809b.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_0c35809b.rrd) |
| Puzzle into groove | Fable 5.1 | 0 | 6.5 | 10,359 | [view](https://openai.robocurve.org/gpt-6-astra/runs/transcripts/rig-4_e409c0ea.html) | [watch](https://openai.robocurve.org/gpt-6-astra/runs/videos/rig-4_e409c0ea.mp4) | [download](https://openai.robocurve.org/gpt-6-astra/runs/rrd/rig-4_e409c0ea.rrd) |

---

## Technical specifications

| Embodiment | Bimanual I2RT YAM arms, 6-DoF per arm with parallel-jaw grippers |
| --- | --- |
| Control | Absolute end-effector poses (`move_to`): x, y, z, yaw, pitch, roll and gripper, per arm. The robot's IK converts poses to joint angles. |
| Observation | Three camera views (top, left wrist, right wrist) plus proprioceptive state, each turn |
| Policy | `agent` policy, medium thinking effort, 20-LLM-call budget, 25% speed cap, default safety guardrails on |
| Models | `gpt-6-astra`, `claude-fable-5` and `claude-fable-5-1` |
| Harness | [Inspect Robots](https://github.com/robocurve/inspect-robots) 0.58.0 |
| Trials | 20 per model per task; puzzle on rig-4 for all models, bowl on rig-3 for the Fable models and rig-1 for Astra |
| Token counts | Wire-level request and response tokens, not billed tokens; cost at list price, $10 / $50 per million input / output tokens for all three models |

---

## Limitations

- Astra's trials were run two days after the Fable trials, and not interleaved with them. The puzzle comparison is on the same rig; the bowl comparison is not: the Fable bowl trials ran on rig-3, which was unavailable.
- Grading was operator-judged with the model known, so scores are open to unconscious bias.
- Costs are list price. Anthropic requests were sent without prompt caching; OpenAI cached about a fifth of Astra's input automatically, which is not discounted here, so Astra's cost is, if anything, overstated.
- Objects were reset by hand between trials, and all models ran at medium reasoning effort only.

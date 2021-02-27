## Contents
* [Sprite ExGFX usage & info](#sprite-exgfx-usage--info)
* [Adding more sprite ExGFXs](#adding-more-sprite-exgfxs)

*** 

### Sprite ExGFX usage & info
This table contains information the tile usage and buffer cost of each sprite alongside with the ExGFX slot(s) they use.

If a sprite has **N/A** in their `ExGFX`, `Tiles` and `Buffer cost` columns it means that it isn't using DSS.

`Buffer cost` means how many ExGFX uses and there's only 8 buffers available at any given time. If you try to load a lot of different sprites at once you will run out of buffers and graphics will begin overwritting themselves before they're even uploaded to VRAM! This shouldn't be an issue during normal gameplay, but it will surely be an actual issue on level load or boss rooms.

| Sprite | ExGFX ID | Tiles | Buffer cost |
| :-- | :-: | :-: | :-: |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#00" id="00">00</a> Green Koopa no shell | `D02` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#01" id="01">01</a> Red Koopa no shell | `D02` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#02" id="02">02</a> Blue Koopa no shell | `D03` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#03" id="03">03</a> Yellow Koopa no shell | `D02` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#04" id="04">04</a> Green Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#05" id="05">05</a> Red Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#06" id="06">06</a> Blue Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#07" id="07">07</a> Yellow Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#08" id="08">08</a> Green Koopa flying left | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#09" id="09">09</a> Green bouncing Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0A" id="0A">0A</a> Red vertical flying Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0B" id="0B">0B</a> Red horizontal flying Koopa | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0C" id="0C">0C</a> Yellow Koopa with wings | `D00` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0D" id="0D">0D</a> Bob-omb | `D0B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0E" id="0E">0E</a> Keyhole | `D71` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#0F" id="0F">0F</a> Goomba | `D04` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#10" id="10">10</a> Bouncing Goomba with wings | `D04` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#11" id="11">11</a> Buzzy Beetle | `D13` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#12" id="12">12</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#13" id="13">13</a> Spiny | `D08` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#14" id="14">14</a> Spiny falling | `D08` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#15" id="15">15</a> Fish, horizontal | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#16" id="16">16</a> Fish, vertical | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#17" id="17">17</a> Fish, created from generator | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#18" id="18">18</a> Surface jumping fish | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#19" id="19">19</a> Display text from level Message Box #1 | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1A" id="1A">1A</a> Classic Piranha Plant | `D05`,`D1A` | `3` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1B" id="1B">1B</a> Bouncing football in place | `D11` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1C" id="1C">1C</a> Bullet Bill | `D12` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1D" id="1D">1D</a> Hopping flame | `D14` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1E" id="1E">1E</a> Lakitu | `D09` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#1F" id="1F">1F</a> Magikoopa | `D2C`,`D2D` | `6` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#20" id="20">20</a> Magikoopa's magic | `D2D` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#21" id="21">21</a> Moving coin | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#22" id="22">22</a> Green vertical net Koopa | `D30` | `10` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#23" id="23">23</a> Red vertical net Koopa | `D30` | `10` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#24" id="24">24</a> Green horizontal net Koopa | `D30` | `10` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#25" id="25">25</a> Red horizontal net Koopa | `D30` | `10` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#26" id="26">26</a> Thwomp | `D2A` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#27" id="27">27</a> Thwimp | `D2B` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#28" id="28">28</a> Big Boo | `D3E` | `17` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#29" id="29">29</a> Koopa Kid | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2A" id="2A">2A</a> Upside down Piranha Plant | `D05`,`D1A` | `3` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2B" id="2B">2B</a> Sumo Brother's fire lightning | `D23` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2C" id="2C">2C</a> Yoshi egg | `D67` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2D" id="2D">2D</a> Baby green Yoshi | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2E" id="2E">2E</a> Spike Top | `D16` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#2F" id="2F">2F</a> Portable spring board | `D57` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#30" id="30">30</a> Dry Bones, throws bones | `D26`,`D27`,`D28` | `10` | `3` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#31" id="31">31</a> Bony Beetle | `D25`,`D27` | `8` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#32" id="32">32</a> Dry Bones, stay on ledge | `D26`,`D27` | `8` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#33" id="33">33</a> Fireball | `D6C` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#34" id="34">34</a> Boss fireball | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#35" id="35">35</a> Green Yoshi | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#36" id="36">36</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#37" id="37">37</a> Boo | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#38" id="38">38</a> Eerie | `D3B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#39" id="39">39</a> Eerie, wave motion | `D3B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3A" id="3A">3A</a> Urchin, fixed | `D4F` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3B" id="3B">3B</a> Urchin, wall detect | `D4F` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3C" id="3C">3C</a> Urchin, wall follow | `D4F` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3D" id="3D">3D</a> Rip Van Fish | `D4A` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3E" id="3E">3E</a> POW | `D73` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#3F" id="3F">3F</a> Para-Goomba | `D0E` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#40" id="40">40</a> Para-Bomb | `D0F` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#41" id="41">41</a> Dolphin, horizontal | `D4B` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#42" id="42">42</a> Dolphin2, horizontal | `D4B` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#43" id="43">43</a> Dolphin, vertical | `D4C` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#44" id="44">44</a> Torpedo Ted | `D4D`,`D4E` | `5` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#45" id="45">45</a> Directional coins | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#46" id="46">46</a> Diggin' Chuck | `D40`,`D41`,`D43` | `24` | `3` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#47" id="47">47</a> Swimming/Jumping fish | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#48" id="48">48</a> Diggin' Chuck's rock | `D44` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#49" id="49">49</a> Growing/shrinking pipe end | `D15` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4A" id="4A">4A</a> Goal Point Question Sphere | `D56` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4B" id="4B">4B</a> Pipe dwelling Lakitu | `D09` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4C" id="4C">4C</a> Exploding Block | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4D" id="4D">4D</a> Ground dwelling Monty Mole | `D21` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4E" id="4E">4E</a> Ledge dwelling Monty Mole | `D21` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#4F" id="4F">4F</a> Jumping Piranha Plant | `D05`,`D06` | `3` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#50" id="50">50</a> Jumping Piranha Plant, spit fire | `D05`,`D06` | `3` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#51" id="51">51</a> Ninji | `D1B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#52" id="52">52</a> Moving ledge hole in ghost house | `D6E` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#53" id="53">53</a> Throw block sprite | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#54" id="54">54</a> Climbing net door | `D33` | `8` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#55" id="55">55</a> Checkerboard platform, horizontal | `D65` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#56" id="56">56</a> Flying rock platform, horizontal | `D53` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#57" id="57">57</a> Checkerboard platform, vertical | `D65` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#58" id="58">58</a> Flying rock platform, vertical | `D53` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#59" id="59">59</a> Turn block bridge, horizontal and vertical | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5A" id="5A">5A</a> Turn block bridge, horizontal | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5B" id="5B">5B</a> Brown platform floating in water | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5C" id="5C">5C</a> Checkerboard platform that falls | `D65` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5D" id="5D">5D</a> Orange platform floating in water | `D54` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5E" id="5E">5E</a> Orange platform, goes on forever | `D54` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#5F" id="5F">5F</a> Brown platform on a chain | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#60" id="60">60</a> Flat green switch palace switch | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#61" id="61">61</a> Floating skulls | `D19` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#62" id="62">62</a> Brown platform, line-guided | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#63" id="63">63</a> Checker/brown platform, line-guided | `D62` or `D65` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#64" id="64">64</a> Rope mechanism, line-guided | `D47`,`D45` | `5` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#65" id="65">65</a> Chainsaw, line-guided | `D46`,`D45` | `5` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#66" id="66">66</a> Upside down chainsaw, line-guided | `D46`,`D45` | `5` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#67" id="67">67</a> Grinder, line-guided | `D34` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#68" id="68">68</a> Fuzz ball, line-guided | `D48` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#69" id="69">69</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6A" id="6A">6A</a> Coin game cloud | `D64` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6B" id="6B">6B</a> Spring board, left wall | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6C" id="6C">6C</a> Spring board, right wall | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6D" id="6D">6D</a> Invisible solid block | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6E" id="6E">6E</a> Dino Rhino | `D5D`,`D5F` | `21` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#6F" id="6F">6F</a> Dino Torch | `D5E`,`D5F` | `13` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#70" id="70">70</a> Pokey | `D1F` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#71" id="71">71</a> Super Koopa, red cape | `D51` | `7` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#72" id="72">72</a> Super Koopa, yellow cape | `D51` | `7` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#73" id="73">73</a> Super Koopa, feather | `D51` | `7` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#74" id="74">74</a> Mushroom | `DE0` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#75" id="75">75</a> Flower | `DE1` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#76" id="76">76</a> Star | `DE3` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#77" id="77">77</a> Feather | `DE2` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#78" id="78">78</a> 1-Up | `DE0` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#79" id="79">79</a> Growing Vine | `D05` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7A" id="7A">7A</a> Firework | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7B" id="7B">7B</a> Goal Point | `D72` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7C" id="7C">7C</a> Princess Peach | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7D" id="7D">7D</a> Balloon | `DE4` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7E" id="7E">7E</a> Flying Red coin | `D6F` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#7F" id="7F">7F</a> Flying yellow 1-Up | `DE0` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#80" id="80">80</a> Key | `D70` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#81" id="81">81</a> Changing item from translucent block | `DE0`,`DE1`,`DE2`,`DE3` | `4` | `4` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#82" id="82">82</a> Bonus game sprite | `DFE`,`DE0`,`DE1`,`DE3` | `4` | `4` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#83" id="83">83</a> Left flying question block | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#84" id="84">84</a> Flying question block | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#85" id="85">85</a> Unused (Pretty sure) | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#86" id="86">86</a> Wiggler | `D0D`,`D0A` | `5` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#87" id="87">87</a> Lakitu's cloud | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#88" id="88">88</a> Unused (Winged cage sprite) | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#89" id="89">89</a> Layer 3 smash | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8A" id="8A">8A</a> Bird from Yoshi's house | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8B" id="8B">8B</a> Puff of smoke from Yoshi's house | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8C" id="8C">8C</a> Fireplace smoke/exit from side screen | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8D" id="8D">8D</a> Ghost house exit sign and door | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8E" id="8E">8E</a> Invisible "Warp Hole" blocks | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#8F" id="8F">8F</a> Scale platforms | `D52` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#90" id="90">90</a> Large green gas bubble | `D6D` | `8` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#91" id="91">91</a> Chargin' Chuck | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#92" id="92">92</a> Splittin' Chuck | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#93" id="93">93</a> Bouncin' Chuck | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#94" id="94">94</a> Whistlin' Chuck | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#95" id="95">95</a> Clapin' Chuck | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#96" id="96">96</a> Unused (Chargin' Chuck clone) | `D41`,`D40` | `17` | `2` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#97" id="97">97</a> Puntin' Chuck | `D42`,`D41`,`D40` | `24` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#98" id="98">98</a> Pitchin' Chuck | `D42`,`D41`,`D40` | `24` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#99" id="99">99</a> Volcano Lotus | `D1E` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9A" id="9A">9A</a> Sumo Brother | `D22` | `11` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9B" id="9B">9B</a> Hammer Brother | `D59` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9C" id="9C">9C</a> Flying blocks for Hammer Brother | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9D" id="9D">9D</a> Bubble with sprite | `D0C`,`D0A` and `D04`,`D07`,`D0B` or ,`DE0` | `3` | `3` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9E" id="9E">9E</a> Ball and Chain | `D2E` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#9F" id="9F">9F</a> Banzai Bill | `D1D` | `12` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A0" id="A0">A0</a> Activates Bowser scene | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A1" id="A1">A1</a> Bowser's bowling ball | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A2" id="A2">A2</a> MechaKoopa | `D60` | `9` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A3" id="A3">A3</a> Grey platform on chain | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A4" id="A4">A4</a> Floating Spike ball | `D55` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A5" id="A5">A5</a> Fuzzball/Sparky, ground-guided | `D32` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A6" id="A6">A6</a> HotHead, ground-guided | `D31` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A7" id="A7">A7</a> Iggy's ball | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A8" id="A8">A8</a> Blargg | `D18` | `8` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#A9" id="A9">A9</a> Reznor | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AA" id="AA">AA</a> Fishbone | `D29` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AB" id="AB">AB</a> Rex | `D20` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AC" id="AC">AC</a> Wooden Spike, moving down and up | `D35` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AD" id="AD">AD</a> Wooden Spike, moving up/down first | `D35` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AE" id="AE">AE</a> Fishin' Boo | `D3F` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#AF" id="AF">AF</a> Boo Block | `D3D` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B0" id="B0">B0</a> Reflecting stream of Boo Buddies | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B1" id="B1">B1</a> Creating/Eating block | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B2" id="B2">B2</a> Falling Spike | `D3A` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B3" id="B3">B3</a> Bowser statue fireball | `D37` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B4" id="B4">B4</a> Grinder, non-line-guided | `D34` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B5" id="B5">B5</a> Sinking fireball used in boss battles | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B6" id="B6">B6</a> Reflecting fireball | `D38` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B7" id="B7">B7</a> Carrot Top lift, upper right | `D5B` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B8" id="B8">B8</a> Carrot Top lift, upper left | `D5B` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#B9" id="B9">B9</a> Info Box | `D74` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BA" id="BA">BA</a> Timed lift | `D5C` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BB" id="BB">BB</a> Grey moving castle block | `D2F` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BC" id="BC">BC</a> Bowser statue | `D36` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BD" id="BD">BD</a> Sliding Koopa without a shell | `D03` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BE" id="BE">BE</a> Swooper bat | `D17` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#BF" id="BF">BF</a> Mega Mole | `D1C` | `8` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C0" id="C0">C0</a> Grey platform on lava | `D53` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C1" id="C1">C1</a> Flying grey turnblocks | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C2" id="C2">C2</a> Blurp fish | `D49` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C3" id="C3">C3</a> Porcu-Puffer fish | `D50` | `5` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C4" id="C4">C4</a> Grey platform that falls | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C5" id="C5">C5</a> Big Boo Boss | `D3E` | `17` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C6" id="C6">C6</a> Dark room with spot light | `D58` | `8` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C7" id="C7">C7</a> Invisible mushroom | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C8" id="C8">C8</a> Light switch block for dark room | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#C9" id="C9">C9</a> Bullet Bill shooter | `D12` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CA" id="CA">CA</a> Torpedo Launcher | `D4E` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CB" id="CB">CB</a> Eerie, generator | `D3B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CC" id="CC">CC</a> Para-Goomba, generator | `D0F` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CD" id="CD">CD</a> Para-Bomb, generator | `D0F` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CE" id="CE">CE</a> Para-Bomb and Para-Goomba, generator | `D10` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#CF" id="CF">CF</a> Dolphin, left, generator | `D4B` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D0" id="D0">D0</a> Dolphin, right, generator | `D4B` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D1" id="D1">D1</a> Jumping fish, generator | `D07` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D2" id="D2">D2</a> Turn off generator 2 (sprite E5) | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D3" id="D3">D3</a> Super Koopa, generator | `D51` | `7` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D4" id="D4">D4</a> Bubble with Goomba and Bob-omb, generator | `D0C` | `1` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D5" id="D5">D5</a> Bullet Bill, generator | `D12` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D6" id="D6">D6</a> Bullet Bill surrounded, generator | `D12` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D7" id="D7">D7</a> Bullet Bill diagonal, generator | `D12` | `4` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D8" id="D8">D8</a> Bowser statue fire breath, generator | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#D9" id="D9">D9</a> Turn off standard generators | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DA" id="DA">DA</a> Green Koopa shell | `D01` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DB" id="DB">DB</a> Red Koopa shell | `D01` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DC" id="DC">DC</a> Blue Koopa shell | `D01` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DD" id="DD">DD</a> Yellow Koopa shell | `D01` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DE" id="DE">DE</a> Group of 5 eeries, wave motion | `D3B` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#DF" id="DF">DF</a> Green bouncing Koopa shell | `D01` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E0" id="E0">E0</a> 3 platforms on chains | `D62` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E1" id="E1">E1</a> Ghost ceiling | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E2" id="E2">E2</a> Boo Buddies, counter clockwise | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E3" id="E3">E3</a> Boo Buddies, clockwise | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E4" id="E4">E4</a> Swooper bat ceiling | `D17` | `3` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E5" id="E5">E5</a> Reappearing ghost, generator 2 | `D3C` | `6` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E6" id="E6">E6</a> Candle flame background | `D39` | `2` | `1` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E7" id="E7">E7</a> Auto-Scroll, Unused? | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E8" id="E8">E8</a> Auto-Scroll | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#E9" id="E9">E9</a> Layer 2 Smash | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#EA" id="EA">EA</a> Layer 2 Scroll | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#EB" id="EB">EB</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#EC" id="EC">EC</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#ED" id="ED">ED</a> Layer 2 Falls | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#EE" id="EE">EE</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#EF" id="EF">EF</a> Layer 2 Scroll | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F0" id="F0">F0</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F1" id="F1">F1</a> Unused | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F2" id="F2">F2</a> Layer 2 On/Off Switch controlled | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F3" id="F3">F3</a> Auto-Scroll level | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F4" id="F4">F4</a> Fast BG scroll | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F5" id="F5">F5</a> Layer 2 sink/rise | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F6" id="F6">F6</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F7" id="F7">F7</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F8" id="F8">F8</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#F9" id="F9">F9</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FA" id="FA">FA</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FB" id="FB">FB</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FC" id="FC">FC</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FD" id="FD">FD</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FE" id="FE">FE</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |
| <a href="https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Graphics#FF" id="FF">FF</a> Unused, fatal error | `N/A` | `N/A` | `N/A` |

***

### Adding more sprite ExGFXs

To add another Sprite ExGFX you must create a 1KiB, 2KiB or 3KiB file with the graphics you want to load with any resource you wish. Its ID should be between D00-DFF unless `!dss_exgfx` is set to another ExGFX page.

**Note:** To ensure the system properly reacts to your ExGFX files, you must be 100% sure it has one of the three sizes mentioned before, any other size may cause weird and unexpected behaviors.

Once the ExGFX are placed in the folder, you can now proceed to add their tile length to a table inside [`pixi/asm/dss/exgfx_lenght.asm`](https://github.com/TheLX5/DynamicSpritesetSystem/blob/master/pixi/asm/dss/exgfx_lenght.asm). The table has $01 means 1 16x16 tile, $02 means 2 16x16 tiles and so on. $00 is treated as an empty file, so this table is 100% required to be properly filled. A good practice would be to document the contents of each ExGFX, that's why you can use the comments at the same file for each entry in the table.

At this point the ExGFX can be safely used with DSS in anything you want. Read the [documentation](https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Documentation) or the [code examples](https://github.com/TheLX5/DynamicSpritesetSystem/wiki/Code-examples) sections in this wiki to know how to use your new ExGFX.

**The following instructons are 100% optional**

The system always tries to load graphics of recently generated/spawned sprites, this is super useful to avoid 1 frame delays on their GFX loading if there's not a lot of things in the queue. To properly use this feature you need to edit a table corresponding to your sprite number (be it regular, custom, extended or cluster) which is located in [`pixi/asm/dss/exgfx_ids.asm`](https://github.com/TheLX5/DynamicSpritesetSystem/blob/master/pixi/asm/dss/exgfx_ids.asm).

To keep everything super organized, it's a good practice to also keep a track of defines for the ExGFXs used so everything remains consistent with the base patch. There's a bunch of "empty"/"unused" defines in [`pixi/asm/ExtraDefines/dynamic_spritesets_defines.asm`](https://github.com/TheLX5/DynamicSpritesetSystem/blob/master/pixi/asm/ExtraDefines/dynamic_spritesets_defines.asm) which can be used for this.
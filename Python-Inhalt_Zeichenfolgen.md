# Zeichenfolgen (Strings) in Python

## Allgemeines

- Eine Zeichenfolge wird durch Zuweisung eines Textes zu einer Variable erzeugt
- Eine Zeichenfolge wird in der Fachsprache als "string" bezeichnet
- Ein string kann Buchstaben, Zahlen, Smybole oder Leerzeichen enthalten

<pre><code>string = 'Ich freue mich hier zu sein!'</code></pre>

<pre><code>string = '#CoderDojo_ist_toll'</code></pre>

<pre><code>string = 'Wir sind heute 4 Kinder'</code></pre>

### Der Apostroph

- Einfache und doppelte Anführungszeichen sind möglich
- Strings müssen in gleichen Anführungszeichen eingeschlossen sein

<pre><code>string = "Das ist der Text"</code></pre>
<pre><code>string = 'Das ist der Text'</code></pre>

## Aufbau von Zeichenfolgen

- Jedem Buchstaben in einer Zeichenfolge ist entsprechend seiner Position eine Zahl zugewiesen (Index)
- Mit diesem Index kann direkt auf den Buchstaben zugegriffen werden
- Der erste Buchstabe hat den Index 0

|   |   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|
| Zeichen | C | o | d | e | r | d | o | j | o |
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

<pre><code>String = 'Ich freue mich hier zu sein!'
Print(string[0] > 'I'
Print(string[4] > 'f'
</code></pre>

## Strings zusammenfügen

- Strings können durch ein "+" miteinander verbunden werden

<pre><code>text3 = text1 + text2</code></pre>

## Texte schneiden

- Mit Hilfe des Index kann auch auf Teile eines strings zugegriffen werden
- Syntax: string[start:ende] -> string[2:5]
  + Das Zeichen an Position "ende" wird nicht ausgegeben

<pre><code>string = 'Ich freue mich hier zu sein!'
print(string[4:9] > 'freue'
print(string[:3] > 'Ich'
print(string[4:] > 'freue mich hier zu sein'
</code></pre>

## Funktionen für Strings

### Länge von Strings

- Mit der Funktion "len()" kann die Anzahl der Zeichen in einem String zurückgegeben werden

<pre><code>len(string)</code></pre>

### Text auftrennen

- Mit der Funktion "split()" werden die einzelnen Wörter eines Satzes in eine Liste übertragen
- Als Trennzeichen dient das Leerzeichen

<pre><code>liste = string.split()</code></pre>

### Groß- und Kleinschreibung

- Mit den Funktionen "upper()" und "lower()" können Strings in Groß- und Kleinbuchstaben umgewandelt werden
  + Großbuchstaben
  
<pre><code>string.upper()</code></pre>

  + Kleinbuchstaben

<pre><code>string.lower()</code></pre>

### Vorhandensein eines Zeichens prüfen

#### Erste Möglichkeit:

<pre><code>'d' in 'CoderDojo'
True
</code></pre>

- Nachteil: An welcher Position das Zeichen steht ist nicht bekannt

#### Zweite Möglichkeit

<pre><code>string.find(str, start, end)</pre></code>

## Zeichen einzeln verarbeiten

- Durch den Index können Zeichen einzeln nacheinander verarbeitet werden
- In einer for-Schleife kann ein Zeichen nach dem anderen aufgerufen werden

<pre><code>for i in range(len(text)):
   print(text[i]) )
</pre></code>

## Wie speichert ein Computer Strings?

- Ein Computer kann ausschließlich Zahlen verarbeiten.
- Die Zahlen werden im Binärformat verarbeitet.

<prep><code>10011010 = 154
 00110110 = 54
 11010000 = 208
</prep></code>

### Binärcode

- Jedem Zeichen wird eine Zahl zugewiesen
- Groß- und Kleinbuchstaben haben unterschiedliche Codes
- Bekannter Binärcode, der auf Computern zum Einsatz kommt: ASCII

<table>

<tbody><tr valign="top">
<td>
<table class="wikitable">

<tbody><tr class="hintergrundfarbe6">
<th>Dez</th>
<th>Hex</th>
<th>Okt</th>
<th>ASCII
</th></tr>
<tr>
<td><i>0</i></td>
<td>0x00</td>
<td>000</td>
<td>NUL
</td></tr>
<tr>
<td><i>1</i></td>
<td>0x01</td>
<td>001</td>
<td>SOH
</td></tr>
<tr>
<td><i>2</i></td>
<td>0x02</td>
<td>002</td>
<td>STX
</td></tr>
<tr>
<td><i>3</i></td>
<td>0x03</td>
<td>003</td>
<td>ETX
</td></tr>
<tr>
<td><i>4</i></td>
<td>0x04</td>
<td>004</td>
<td>EOT
</td></tr>
<tr>
<td><i>5</i></td>
<td>0x05</td>
<td>005</td>
<td>ENQ
</td></tr>
<tr>
<td><i>6</i></td>
<td>0x06</td>
<td>006</td>
<td>ACK
</td></tr>
<tr>
<td><i>7</i></td>
<td>0x07</td>
<td>007</td>
<td>BEL
</td></tr>
<tr>
<td><i>8</i></td>
<td>0x08</td>
<td>010</td>
<td>BS
</td></tr>
<tr>
<td><i>9</i></td>
<td>0x09</td>
<td>011</td>
<td>HT
</td></tr>
<tr>
<td><i>10</i></td>
<td>0x0A</td>
<td>012</td>
<td>LF
</td></tr>
<tr>
<td><i>11</i></td>
<td>0x0B</td>
<td>013</td>
<td>VT
</td></tr>
<tr>
<td><i>12</i></td>
<td>0x0C</td>
<td>014</td>
<td>FF
</td></tr>
<tr>
<td><i>13</i></td>
<td>0x0D</td>
<td>015</td>
<td>CR
</td></tr>
<tr>
<td><i>14</i></td>
<td>0x0E</td>
<td>016</td>
<td>SO
</td></tr>
<tr>
<td><i>15</i></td>
<td>0x0F</td>
<td>017</td>
<td>SI
</td></tr>
<tr>
<td><i>16</i></td>
<td>0x10</td>
<td>020</td>
<td>DLE
</td></tr>
<tr>
<td><i>17</i></td>
<td>0x11</td>
<td>021</td>
<td>DC1
</td></tr>
<tr>
<td><i>18</i></td>
<td>0x12</td>
<td>022</td>
<td>DC2
</td></tr>
<tr>
<td><i>19</i></td>
<td>0x13</td>
<td>023</td>
<td>DC3
</td></tr>
<tr>
<td><i>20</i></td>
<td>0x14</td>
<td>024</td>
<td>DC4
</td></tr>
<tr>
<td><i>21</i></td>
<td>0x15</td>
<td>025</td>
<td>NAK
</td></tr>
<tr>
<td><i>22</i></td>
<td>0x16</td>
<td>026</td>
<td>SYN
</td></tr>
<tr>
<td><i>23</i></td>
<td>0x17</td>
<td>027</td>
<td>ETB
</td></tr>
<tr>
<td><i>24</i></td>
<td>0x18</td>
<td>030</td>
<td>CAN
</td></tr>
<tr>
<td><i>25</i></td>
<td>0x19</td>
<td>031</td>
<td>EM
</td></tr>
<tr>
<td><i>26</i></td>
<td>0x1A</td>
<td>032</td>
<td>SUB
</td></tr>
<tr>
<td><i>27</i></td>
<td>0x1B</td>
<td>033</td>
<td>ESC
</td></tr>
<tr>
<td><i>28</i></td>
<td>0x1C</td>
<td>034</td>
<td>FS
</td></tr>
<tr>
<td><i>29</i></td>
<td>0x1D</td>
<td>035</td>
<td>GS
</td></tr>
<tr>
<td><i>30</i></td>
<td>0x1E</td>
<td>036</td>
<td>RS
</td></tr>
<tr>
<td><i>31</i></td>
<td>0x1F</td>
<td>037</td>
<td>US
</td></tr></tbody></table>
</td>
<td>
<table class="wikitable">

<tbody><tr class="hintergrundfarbe6">
<th>Dez</th>
<th>Hex</th>
<th>Okt</th>
<th>ASCII
</th></tr>
<tr>
<td><i>32</i></td>
<td>0x20</td>
<td>040</td>
<td>SP
</td></tr>
<tr>
<td><i>33</i></td>
<td>0x21</td>
<td>041</td>
<td>!
</td></tr>
<tr>
<td><i>34</i></td>
<td>0x22</td>
<td>042</td>
<td>"
</td></tr>
<tr>
<td><i>35</i></td>
<td>0x23</td>
<td>043</td>
<td>#
</td></tr>
<tr>
<td><i>36</i></td>
<td>0x24</td>
<td>044</td>
<td>$
</td></tr>
<tr>
<td><i>37</i></td>
<td>0x25</td>
<td>045</td>
<td>%
</td></tr>
<tr>
<td><i>38</i></td>
<td>0x26</td>
<td>046</td>
<td>&amp;
</td></tr>
<tr>
<td><i>39</i></td>
<td>0x27</td>
<td>047</td>
<td>'
</td></tr>
<tr>
<td><i>40</i></td>
<td>0x28</td>
<td>050</td>
<td>(&nbsp;
</td></tr>
<tr>
<td><i>41</i></td>
<td>0x29</td>
<td>051</td>
<td>&nbsp;)
</td></tr>
<tr>
<td><i>42</i></td>
<td>0x2A</td>
<td>052</td>
<td>*
</td></tr>
<tr>
<td><i>43</i></td>
<td>0x2B</td>
<td>053</td>
<td>+
</td></tr>
<tr>
<td><i>44</i></td>
<td>0x2C</td>
<td>054</td>
<td>,
</td></tr>
<tr>
<td><i>45</i></td>
<td>0x2D</td>
<td>055</td>
<td>-
</td></tr>
<tr>
<td><i>46</i></td>
<td>0x2E</td>
<td>056</td>
<td>.
</td></tr>
<tr>
<td><i>47</i></td>
<td>0x2F</td>
<td>057</td>
<td>/
</td></tr>
<tr>
<td><i>48</i></td>
<td>0x30</td>
<td>060</td>
<td>0
</td></tr>
<tr>
<td><i>49</i></td>
<td>0x31</td>
<td>061</td>
<td>1
</td></tr>
<tr>
<td><i>50</i></td>
<td>0x32</td>
<td>062</td>
<td>2
</td></tr>
<tr>
<td><i>51</i></td>
<td>0x33</td>
<td>063</td>
<td>3
</td></tr>
<tr>
<td><i>52</i></td>
<td>0x34</td>
<td>064</td>
<td>4
</td></tr>
<tr>
<td><i>53</i></td>
<td>0x35</td>
<td>065</td>
<td>5
</td></tr>
<tr>
<td><i>54</i></td>
<td>0x36</td>
<td>066</td>
<td>6
</td></tr>
<tr>
<td><i>55</i></td>
<td>0x37</td>
<td>067</td>
<td>7
</td></tr>
<tr>
<td><i>56</i></td>
<td>0x38</td>
<td>070</td>
<td>8
</td></tr>
<tr>
<td><i>57</i></td>
<td>0x39</td>
<td>071</td>
<td>9
</td></tr>
<tr>
<td><i>58</i></td>
<td>0x3A</td>
<td>072</td>
<td>:
</td></tr>
<tr>
<td><i>59</i></td>
<td>0x3B</td>
<td>073</td>
<td>;
</td></tr>
<tr>
<td><i>60</i></td>
<td>0x3C</td>
<td>074</td>
<td>&lt;
</td></tr>
<tr>
<td><i>61</i></td>
<td>0x3D</td>
<td>075</td>
<td>=
</td></tr>
<tr>
<td><i>62</i></td>
<td>0x3E</td>
<td>076</td>
<td>&gt;
</td></tr>
<tr>
<td><i>63</i></td>
<td>0x3F</td>
<td>077</td>
<td>?
</td></tr></tbody></table>
</td>
<td>
<table class="wikitable">

<tbody><tr class="hintergrundfarbe6">
<th>Dez</th>
<th>Hex</th>
<th>Okt</th>
<th>ASCII
</th></tr>
<tr>
<td><i>64</i></td>
<td>0x40</td>
<td>100</td>
<td>@
</td></tr>
<tr>
<td><i>65</i></td>
<td>0x41</td>
<td>101</td>
<td>A
</td></tr>
<tr>
<td><i>66</i></td>
<td>0x42</td>
<td>102</td>
<td>B
</td></tr>
<tr>
<td><i>67</i></td>
<td>0x43</td>
<td>103</td>
<td>C
</td></tr>
<tr>
<td><i>68</i></td>
<td>0x44</td>
<td>104</td>
<td>D
</td></tr>
<tr>
<td><i>69</i></td>
<td>0x45</td>
<td>105</td>
<td>E
</td></tr>
<tr>
<td><i>70</i></td>
<td>0x46</td>
<td>106</td>
<td>F
</td></tr>
<tr>
<td><i>71</i></td>
<td>0x47</td>
<td>107</td>
<td>G
</td></tr>
<tr>
<td><i>72</i></td>
<td>0x48</td>
<td>110</td>
<td>H
</td></tr>
<tr>
<td><i>73</i></td>
<td>0x49</td>
<td>111</td>
<td>I
</td></tr>
<tr>
<td><i>74</i></td>
<td>0x4A</td>
<td>112</td>
<td>J
</td></tr>
<tr>
<td><i>75</i></td>
<td>0x4B</td>
<td>113</td>
<td>K
</td></tr>
<tr>
<td><i>76</i></td>
<td>0x4C</td>
<td>114</td>
<td>L
</td></tr>
<tr>
<td><i>77</i></td>
<td>0x4D</td>
<td>115</td>
<td>M
</td></tr>
<tr>
<td><i>78</i></td>
<td>0x4E</td>
<td>116</td>
<td>N
</td></tr>
<tr>
<td><i>79</i></td>
<td>0x4F</td>
<td>117</td>
<td>O
</td></tr>
<tr>
<td><i>80</i></td>
<td>0x50</td>
<td>120</td>
<td>P
</td></tr>
<tr>
<td><i>81</i></td>
<td>0x51</td>
<td>121</td>
<td>Q
</td></tr>
<tr>
<td><i>82</i></td>
<td>0x52</td>
<td>122</td>
<td>R
</td></tr>
<tr>
<td><i>83</i></td>
<td>0x53</td>
<td>123</td>
<td>S
</td></tr>
<tr>
<td><i>84</i></td>
<td>0x54</td>
<td>124</td>
<td>T
</td></tr>
<tr>
<td><i>85</i></td>
<td>0x55</td>
<td>125</td>
<td>U
</td></tr>
<tr>
<td><i>86</i></td>
<td>0x56</td>
<td>126</td>
<td>V
</td></tr>
<tr>
<td><i>87</i></td>
<td>0x57</td>
<td>127</td>
<td>W
</td></tr>
<tr>
<td><i>88</i></td>
<td>0x58</td>
<td>130</td>
<td>X
</td></tr>
<tr>
<td><i>89</i></td>
<td>0x59</td>
<td>131</td>
<td>Y
</td></tr>
<tr>
<td><i>90</i></td>
<td>0x5A</td>
<td>132</td>
<td>Z
</td></tr>
<tr>
<td><i>91</i></td>
<td>0x5B</td>
<td>133</td>
<td>[
</td></tr>
<tr>
<td><i>92</i></td>
<td>0x5C</td>
<td>134</td>
<td>\
</td></tr>
<tr>
<td><i>93</i></td>
<td>0x5D</td>
<td>135</td>
<td>]
</td></tr>
<tr>
<td><i>94</i></td>
<td>0x5E</td>
<td>136</td>
<td>^
</td></tr>
<tr>
<td><i>95</i></td>
<td>0x5F</td>
<td>137</td>
<td>_
</td></tr></tbody></table>
</td>
<td>
<table class="wikitable">

<tbody><tr class="hintergrundfarbe6">
<th>Dez</th>
<th>Hex</th>
<th>Okt</th>
<th>ASCII
</th></tr>
<tr>
<td><i>96</i></td>
<td>0x60</td>
<td>140</td>
<td>`
</td></tr>
<tr>
<td><i>97</i></td>
<td>0x61</td>
<td>141</td>
<td>a
</td></tr>
<tr>
<td><i>98</i></td>
<td>0x62</td>
<td>142</td>
<td>b
</td></tr>
<tr>
<td><i>99</i></td>
<td>0x63</td>
<td>143</td>
<td>c
</td></tr>
<tr>
<td><i>100</i></td>
<td>0x64</td>
<td>144</td>
<td>d
</td></tr>
<tr>
<td><i>101</i></td>
<td>0x65</td>
<td>145</td>
<td>e
</td></tr>
<tr>
<td><i>102</i></td>
<td>0x66</td>
<td>146</td>
<td>f
</td></tr>
<tr>
<td><i>103</i></td>
<td>0x67</td>
<td>147</td>
<td>g
</td></tr>
<tr>
<td><i>104</i></td>
<td>0x68</td>
<td>150</td>
<td>h
</td></tr>
<tr>
<td><i>105</i></td>
<td>0x69</td>
<td>151</td>
<td>i
</td></tr>
<tr>
<td><i>106</i></td>
<td>0x6A</td>
<td>152</td>
<td>j
</td></tr>
<tr>
<td><i>107</i></td>
<td>0x6B</td>
<td>153</td>
<td>k
</td></tr>
<tr>
<td><i>108</i></td>
<td>0x6C</td>
<td>154</td>
<td>l
</td></tr>
<tr>
<td><i>109</i></td>
<td>0x6D</td>
<td>155</td>
<td>m
</td></tr>
<tr>
<td><i>110</i></td>
<td>0x6E</td>
<td>156</td>
<td>n
</td></tr>
<tr>
<td><i>111</i></td>
<td>0x6F</td>
<td>157</td>
<td>o
</td></tr>
<tr>
<td><i>112</i></td>
<td>0x70</td>
<td>160</td>
<td>p
</td></tr>
<tr>
<td><i>113</i></td>
<td>0x71</td>
<td>161</td>
<td>q
</td></tr>
<tr>
<td><i>114</i></td>
<td>0x72</td>
<td>162</td>
<td>r
</td></tr>
<tr>
<td><i>115</i></td>
<td>0x73</td>
<td>163</td>
<td>s
</td></tr>
<tr>
<td><i>116</i></td>
<td>0x74</td>
<td>164</td>
<td>t
</td></tr>
<tr>
<td><i>117</i></td>
<td>0x75</td>
<td>165</td>
<td>u
</td></tr>
<tr>
<td><i>118</i></td>
<td>0x76</td>
<td>166</td>
<td>v
</td></tr>
<tr>
<td><i>119</i></td>
<td>0x77</td>
<td>167</td>
<td>w
</td></tr>
<tr>
<td><i>120</i></td>
<td>0x78</td>
<td>170</td>
<td>x
</td></tr>
<tr>
<td><i>121</i></td>
<td>0x79</td>
<td>171</td>
<td>y
</td></tr>
<tr>
<td><i>122</i></td>
<td>0x7A</td>
<td>172</td>
<td>z
</td></tr>
<tr>
<td><i>123</i></td>
<td>0x7B</td>
<td>173</td>
<td>{
</td></tr>
<tr>
<td><i>124</i></td>
<td>0x7C</td>
<td>174</td>
<td>|
</td></tr>
<tr>
<td><i>125</i></td>
<td>0x7D</td>
<td>175</td>
<td>}
</td></tr>
<tr>
<td><i>126</i></td>
<td>0x7E</td>
<td>176</td>
<td>~
</td></tr>
<tr>
<td><i>127</i></td>
<td>0x7F</td>
<td>177</td>
<td>DEL
</td></tr></tbody></table>
</td></tr></tbody></table>
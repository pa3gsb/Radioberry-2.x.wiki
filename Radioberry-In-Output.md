
# Radioberry In and Output

In and Output uses the Connector CN301.

Take care, signals are not buffered and are directly connected to the FPGA.


## Pin connections
<table style="width:100%">

  <tr>
    <th>function</th>
    <th>fpga</th>
    <th>Pin</th>
    <th>Pin</th>
    <th>fpga</th>
    <th>function</th>
  </tr>
  <tr>
    <td>5V </td>
    <td> - </td>
    <td>1</td>
    <td>2</td>
    <td> - </td>
    <td>3V3</td>
  </tr>
  <tr>
    <td>ptt_out / preamp exttr</td>
    <td>144</td>
    <td>3</td>
    <td>4</td>
    <td>143</td>
    <td>preamp inttr</td>
  </tr>

  <tr>
    <td>RPI-Keyer-dash (pihpsdr)</td>
    <td>142</td>
    <td>5</td>
    <td>6</td>
    <td>141</td>
    <td>RPI-Keyer-dot (pihpsdr)</td>
  </tr>

  <tr>
    <td>preamp bias</td>
    <td>137</td>
    <td>7</td>
    <td>8</td>
    <td>136</td>
    <td>preamp envpa</td>
  </tr>

  <tr>
    <td>no use</td>
    <td>135</td>
    <td>9</td>
    <td>10</td>
    <td>133</td>
    <td>no use</td>
  </tr>

  <tr>
    <td>no use</td>
    <td>132</td>
    <td>11</td>
    <td>12</td>
    <td>125</td>
    <td>no use</td>
  </tr>

  <tr>
    <td>push-to-talk (in)</td>
    <td>121</td>
    <td>13</td>
    <td>14</td>
    <td>120</td>
    <td>key input</td>
  </tr>

  <tr>
    <td>reserved for fpga SDA</td>
    <td>119</td>
    <td>15</td>
    <td>16</td>
    <td>115</td>
    <td>reserved for fpga SCL</td>
  </tr>

  <tr>
    <td>SDA from J8 RPI</td>
    <td>pi</td>
    <td>17</td>
    <td>18</td>
    <td>pi</td>
    <td>SCL from J8 RPI</td>
  </tr>

  <tr>
    <td>Ground</td>
    <td>-</td>
    <td>19</td>
    <td>20</td>
    <td>-</td>
    <td>Ground</td>
  </tr>

</table>

[[images/radioberry-cn301.PNG]]

## Remarks

The keyer connections are using a weak pull up of the FPGA; as said be carefull... direct connection with FPGA.

There are 3 filter boards , controlled via i2c, supported:

1. Alex board using address  0x21  ; PCA9555 i2c chip
2. Generic filter board by VA2SAJ using address 0x22 ; Arduino filter board interface switcher address for VA2SAJ Generic Filter Switching Board
3. N2ADR board using address 0x20

Pin 9 and 10 ; reqular IO or adding LVDS if termination is required place R306

Pin 11 and 12; reqular IO or adding LVDS if termination is required place R305

Pin 13 and 14; by placing R307 and R308 (or using the FPGA internal pull up) makes fast io or i2c extension possible.
But for now the dot and dashes for cw keyer.

Pin 15 and 16; by placing R303 and R304 (or using the FPGA internal pull up) makes fast io or i2c extension possible.


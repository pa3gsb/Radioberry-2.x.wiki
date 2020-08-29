
# Radioberry In and Output


RPI4 NEED TO UPDATE THIS PAGE

In and Output uses the Connector CN301.

Take care, signals are not buffered and are directly connected to the FPGA.

NOTE: This connection diagram is only valid for the standalone version.
As present in the latest release: https://github.com/pa3gsb/Radioberry-2.x/releases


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
    <td>ptt_out</td>
    <td>144</td>
    <td>3</td>
    <td>4</td>
    <td>143</td>
    <td>logic high if  frequency > 24000000</td>
  </tr>

  <tr>
    <td>logic high if  frequency  > 20000000</td>
    <td>142</td>
    <td>5</td>
    <td>6</td>
    <td>141</td>
    <td>logic high if  frequency  > 16500000</td>
  </tr>

  <tr>
    <td>logic high if  frequency  > 8000000</td>
    <td>137</td>
    <td>7</td>
    <td>8</td>
    <td>136</td>
    <td>logic high if  frequency  > 5000000</td>
  </tr>

  <tr>
    <td>logic high if  frequency  > 2500000</td>
    <td>135</td>
    <td>9</td>
    <td>10</td>
    <td>133</td>
    <td>logic high for all other frequencues</td>
  </tr>

  <tr>
    <td>not used yet</td>
    <td>132</td>
    <td>11</td>
    <td>12</td>
    <td>125</td>
    <td>not used yet</td>
  </tr>

  <tr>
    <td>KEY_DASH</td>
    <td>121</td>
    <td>13</td>
    <td>14</td>
    <td>120</td>
    <td>KEY_DOT</td>
  </tr>

  <tr>
    <td>not used yet</td>
    <td>119</td>
    <td>15</td>
    <td>16</td>
    <td>115</td>
    <td>not used yet</td>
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
    <td>15</td>
    <td>20</td>
    <td>-</td>
    <td>Ground</td>
  </tr>

</table>

## Remarks

For bandfilter switching iam thinking of an i2c based solution..... 

Pin 9 and 10 ; reqular IO or adding LVDS if termination is required place R306
But for now use for bandfilter.

Pin 11 and 12; reqular IO or adding LVDS if termination is required place R305

Pin 13 and 14; by placing R307 and R308 (or using the FPGA internal pull up) makes fast io or i2c extension possible.
But for now the dot and dashes for cw keyer.

Pin 15 and 16; by placing R303 and R304 (or using the FPGA internal pull up) makes fast io or i2c extension possible.


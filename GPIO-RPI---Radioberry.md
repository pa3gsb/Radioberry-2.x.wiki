# GPIO - Radioberry

## Raspberry PI GPIO EXPANSION J8

The table shows the coupling to the radioberry radio card.

### This is the layout used for RPI-4.

<table style="width:100%">

  <tr>
    <th>function</th>
    <th>fpga</th>
    <th>BCM</th>
    <th>Pin</th>
    <th>Pin</th>
    <th>BCM</th> 
    <th>fpga</th>
    <th>function</th>
  </tr>
  <tr>
    <td> 3V3 </td>
    <td> - </td> 
    <td> - </td>
    <td>1</td>
    <td>2</td>
    <td> - </td>
    <td> - </td> 
    <td> 5V</td>
  </tr>
  <tr>
    <td> i2c-SDA</td>
    <td>-</td> 
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td> -</td>
    <td> - </td> 
    <td> 5V</td>
  </tr>
  <tr>
    <td>i2c-SCL</td>
    <td>-</td> 
    <td> 3 </td>
    <td>5</td>
    <td>6</td>
    <td> - </td>
    <td> - </td> 
    <td> Ground</td>
  </tr>

  <tr>
    <td>No use</td>
    <td>55</td> 
    <td> 4 </td>
    <td>7</td>
    <td>8</td>
    <td> 14 </td>
    <td> - </td> 
    <td> No use</td>
  </tr>

  <tr>
    <td>Ground</td>
    <td> - </td> 
    <td> - </td>
    <td>9</td>
    <td>10</td>
    <td> 15 </td>
    <td> - </td> 
    <td> No use</td>
  </tr>

  <tr>
    <td>pi_cwl</td>
    <td>113</td> 
    <td>17</td>
    <td>11</td>
    <td>12</td>
    <td>18</td>
    <td>33</td> 
    <td>pi_rx_data[4]</td>
  </tr>

  <tr>
    <td>NCONFIG</td>
    <td>14</td> 
    <td>27</td>
    <td>13</td>
    <td>14</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

  <tr>
    <td>CONF_DONE</td>
    <td>92</td> 
    <td>22</td>
    <td>15</td>
    <td>16</td>
    <td>23</td>
    <td>39</td> 
    <td>pi_rx_data[7]</td>
  </tr>

  <tr>
    <td>3V3</td>
    <td>-</td> 
    <td>-</td>
    <td>17</td>
    <td>18</td>
    <td>24</td>
    <td>12</td> 
    <td>DCLK</td>
  </tr>

  <tr>
    <td>pi_spi_mosi</td>
    <td>60</td> 
    <td>10</td>
    <td>19</td>
    <td>20</td>
    <td> - </td>
    <td> - </td> 
    <td>Ground</td>
  </tr>

  <tr>
    <td>pi_spi_miso</td>
    <td>59</td> 
    <td>9</td>
    <td>21</td>
    <td>22</td>
    <td>25</td>
    <td>31</td> 
    <td>pi_rx_samples</td>
  </tr>

  <tr>
    <td>pi_spi_sck</td>
    <td>58</td> 
    <td>11</td>
    <td>23</td>
    <td>24</td>
    <td>8</td>
    <td>51</td> 
    <td>pi_spi_ce[0]</td>
  </tr>

  <tr>
    <td>Ground</td>
    <td>-</td> 
    <td>-</td>
    <td>25</td>
    <td>26</td>
    <td>7</td>
    <td>50</td> 
    <td>pi_spi_ce[1]</td>
  </tr>

  <tr>
    <td>No use</td>
    <td>-</td> 
    <td>-</td>
    <td>27</td>
    <td>28</td>
    <td>-</td>
    <td>-</td> 
    <td>No use</td>
  </tr>

  <tr>
    <td>pi_rx_data[0]</td>
    <td>32</td> 
    <td>5</td>
    <td>29</td>
    <td>30</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

 <tr>
    <td>pi_rx_clk</td>
    <td>54</td> 
    <td>6</td>
    <td>31</td>
    <td>32</td>
    <td>12</td>
    <td>49</td> 
    <td>pi_rx_data[1]</td>
  </tr>

 <tr>
    <td>DATA / pi_rx_data[2]</td>
    <td>13</td> 
    <td>13</td>
    <td>33</td>
    <td>34</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

 <tr>
    <td>pi_rx_data[5]</td>
    <td>44</td> 
    <td>19</td>
    <td>35</td>
    <td>36</td>
    <td>16</td>
    <td>46</td> 
    <td>pi_rx_data[3]</td>
  </tr>

 <tr>
    <td>NSTATUS</td>
    <td>9</td> 
    <td>26</td>
    <td>37</td>
    <td>38</td>
    <td>20</td>
    <td>43</td> 
    <td>pi_rx_data[6]</td>
  </tr>

 <tr>
    <td>Ground</td>
    <td>-</td> 
    <td>-</td>
    <td>39</td>
    <td>40</td>
    <td>21</td>
    <td>42</td> 
    <td>pi_cwr</td>
  </tr>

</table>

RPI-4 Layout but also RPI-5 no PIO mode.


### RPI-5 Layout (Running in PIO mode)


<table style="width:100%">

  <tr>
    <th>function</th>
    <th>fpga</th>
    <th>BCM</th>
    <th>Pin</th>
    <th>Pin</th>
    <th>BCM</th> 
    <th>fpga</th>
    <th>function</th>
  </tr>
  <tr>
    <td> 3V3 </td>
    <td> - </td> 
    <td> - </td>
    <td>1</td>
    <td>2</td>
    <td> - </td>
    <td> - </td> 
    <td> 5V</td>
  </tr>
  <tr>
    <td> i2c-SDA</td>
    <td>-</td> 
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td> -</td>
    <td> - </td> 
    <td> 5V</td>
  </tr>
  <tr>
    <td>i2c-SCL</td>
    <td>-</td> 
    <td> 3 </td>
    <td>5</td>
    <td>6</td>
    <td> - </td>
    <td> - </td> 
    <td> Ground</td>
  </tr>

  <tr>
    <td>pi_tx_clk</td>
    <td>55</td> 
    <td> 4 </td>
    <td>7</td>
    <td>8</td>
    <td> 14 </td>
    <td> - </td> 
    <td> No use</td>
  </tr>

  <tr>
    <td>Ground</td>
    <td> - </td> 
    <td> - </td>
    <td>9</td>
    <td>10</td>
    <td> 15 </td>
    <td> - </td> 
    <td> No use</td>
  </tr>

  <tr>
    <td>pi_cwl</td>
    <td>113</td> 
    <td>17</td>
    <td>11</td>
    <td>12</td>
    <td>18</td>
    <td>33</td> 
    <td>pi_rx_data[0]</td>
  </tr>

  <tr>
    <td>NCONFIG</td>
    <td>14</td> 
    <td>27</td>
    <td>13</td>
    <td>14</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

  <tr>
    <td>CONF_DONE</td>
    <td>92</td> 
    <td>22</td>
    <td>15</td>
    <td>16</td>
    <td>23</td>
    <td>39</td> 
    <td>No use</td>
  </tr>

  <tr>
    <td>3V3</td>
    <td>-</td> 
    <td>-</td>
    <td>17</td>
    <td>18</td>
    <td>24</td>
    <td>12</td> 
    <td>DCLK</td>
  </tr>

  <tr>
    <td>pi_spi_mosi</td>
    <td>60</td> 
    <td>10</td>
    <td>19</td>
    <td>20</td>
    <td> - </td>
    <td> - </td> 
    <td>Ground</td>
  </tr>

  <tr>
    <td>pi_spi_miso</td>
    <td>59</td> 
    <td>9</td>
    <td>21</td>
    <td>22</td>
    <td>25</td>
    <td>31</td> 
    <td>pi_rx_samples</td>
  </tr>

  <tr>
    <td>pi_spi_sck</td>
    <td>58</td> 
    <td>11</td>
    <td>23</td>
    <td>24</td>
    <td>8</td>
    <td>51</td> 
    <td>pi_spi_ce[0]</td>
  </tr>

  <tr>
    <td>Ground</td>
    <td>-</td> 
    <td>-</td>
    <td>25</td>
    <td>26</td>
    <td>7</td>
    <td>50</td> 
    <td>pi_spi_ce[1]</td>
  </tr>

  <tr>
    <td>No use</td>
    <td>-</td> 
    <td>-</td>
    <td>27</td>
    <td>28</td>
    <td>-</td>
    <td>-</td> 
    <td>No use</td>
  </tr>

  <tr>
    <td>pi_tx_data</td>
    <td>32</td> 
    <td>5</td>
    <td>29</td>
    <td>30</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

 <tr>
    <td>pi_rx_clk</td>
    <td>54</td> 
    <td>6</td>
    <td>31</td>
    <td>32</td>
    <td>12</td>
    <td>49</td> 
    <td>pi_tx_ready</td>
  </tr>

 <tr>
    <td>DATA / pi_cwr</td>
    <td>13</td> 
    <td>13</td>
    <td>33</td>
    <td>34</td>
    <td>-</td>
    <td>-</td> 
    <td>Ground</td>
  </tr>

 <tr>
    <td>pi_rx_data[1]</td>
    <td>44</td> 
    <td>19</td>
    <td>35</td>
    <td>36</td>
    <td>16</td>
    <td>46</td> 
    <td>pi_rx_data[3]</td>
  </tr>

 <tr>
    <td>NSTATUS</td>
    <td>9</td> 
    <td>26</td>
    <td>37</td>
    <td>38</td>
    <td>20</td>
    <td>43</td> 
    <td>pi_rx_data[2]</td>
  </tr>

 <tr>
    <td>Ground</td>
    <td>-</td> 
    <td>-</td>
    <td>39</td>
    <td>40</td>
    <td>21</td>
    <td>42</td> 
    <td>pi_rx_data[3]</td>
  </tr>

</table>



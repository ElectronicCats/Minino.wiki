# Minino

<p align=center>
 <img src="https://github.com/user-attachments/assets/049caf8c-1e4d-4de4-8b5d-de10071ec907" height=500 />
 <img src="https://github.com/ElectronicCats/Minino/assets/107638696/f1e258b6-6168-46b6-b78f-b8b509045517" height=500 />
</p>
<p align=center>
<a href="https://electroniccats.com/store/minino/">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/44976441/0c617467-052b-4ab1-a3b9-ba36e1f55a91" width="200" height="104" />
 </a>
</p>

## Features
Minino is an outstanding tool where you can visualize and navigate through the menus with the buttons on the board. Additionally, Minino is portable, and there is no need to be connected through USB to work (it can be powered by 3xAAA batteries).

Minino features utilize the ESP32 and the GPS module's (ATGM336H) capabilities for network security testing to identify and address vulnerabilities, especially on Wi-Fi networks. Additionally, you can use their [I2C](https://en.wikipedia.org/wiki/I2C#:~:text=I2C%20), [UART](https://es.wikipedia.org/wiki/Universal_Asynchronous_Receiver-Transmitter), and digital pins to retrieve data from any other external modules. 

Minino has a preloaded firmware that includes the features described in this wiki. However, you can build your own firmware using the [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) framework.

Compatible with CatSniffer's [**PyCatSniffer**](https://github.com/ElectronicCats/CatSniffer/wiki/06.-Supported-Software#pycatsniffer-tool) and [Wireshark](https://www.wireshark.org/), reading the sniffed data is easier than ever.

## Technical Specifications

>[!IMPORTANT]
> The microcontroller on this board runs at 3.3V, which means that you must never apply more than 3.3V to its Digital and Analog pins. 

>[!Note]
>Powering Minino with lower voltage levels may result in unexpected restarts or crashes, [visit the FAQs for more information](https://github.com/ElectronicCats/Minino/wiki/5.-FAQs#minino-is-restartingcrashing-after-running-an-app-).

<table><thead>
  <tr>
    <th colspan="4">Board</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Name</td>
    <td colspan="3">Minino</td>
  </tr>
  <tr>
    <td colspan="4"><b>Microcontroller</b></td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://www.espressif.com/sites/default/files/documentation/esp32-c6_datasheet_en.pdf">ESP32-C6</td>
  </tr>
  <tr>
    <td colspan="4"><b>USB connector</b></td>
  </tr>
  <tr>
    <td colspan="4">USB-C</td>
  </tr>
  <tr>
    <td colspan="4"><b>Pins</b></td>
  </tr>
  <tr>
    <td>Digital I/O Pins</td>
    <td colspan="3">1 (D11)</td>
  </tr>
  <tr>
    <td colspan="4"><b>Connectivity</b></td>
  </tr>
  <tr>
    <td>WiFi</td>
    <td colspan="3">ESP32-C6-WROOM-1 ESPRESSIF module</td>
  </tr>
  <tr>
    <td>GPS</td>
    <td colspan="3"><a href="https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/1810261521_ZHONGKEWEI-ATGM336H-5N31_C90770.pdf">ATGM336H Zhongkewei module</td>
  </tr>
  <tr>
    <td colspan="4"><b>Communication</b></td>
  </tr>
  <tr>
    <td>UART</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td>I2C</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td colspan="4"><b>Power</b></td>
  </tr>
  <tr>
    <td>I/O Voltage</td>
    <td colspan="3">3.3V</td>
  </tr>
  <tr>
    <td>Supported battery</td>
    <td colspan="3">3xAAA, holder included</td>
  </tr>
  <tr>
    <td colspan="4"><b>Clock speed</b></td>
  </tr>
  <tr>
    <td>Main Processor</td>
    <td colspan="3">ESP32-C6 up to 160 MHz</td>
  </tr>
  <tr>
    <td colspan="4"><b><b>Memory</b></b></td>
  </tr>
  <tr>
    <td>ESP32-C6</td>
    <td colspan="3">8MB </td>
  </tr>
 <tr>
    <td>External microSD card</td>
    <td colspan="3">Up to 2TB </td>
  </tr>
  <tr>
    <td colspan="4"><b>Dimensions</b></td>
  </tr>
  <tr>
    <td>Width</td>
    <td colspan="3">82.5 mm</td>
  </tr>
  <tr>
    <td>Length</td>
    <td colspan="3">110 mm</td>
  </tr>
</tbody></table>

## Downloadable resources

<table>
  <thead>
    <tr>
      <td style="padding-right: 20px;"><a href="https://github.com/ElectronicCats/Minino/tree/main/hardware"><b>CAD Files</b></a></td>
      <td><a href="https://github.com/ElectronicCats/Minino/tree/main/case"><b>3D Case Files</b></a></td>
    </tr>
  </thead>
</table>

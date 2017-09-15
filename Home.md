**NEOMON** (**Neonate Monitor**) is an ESP8266 and MAX30100 powered open source wearable-ready device. Its primary usage is to monitor newborn vital signs namely Heartbeat (BPM), SpO2 (Blood Oxygen Saturation) and also Body Temperature (°C/°F). These vital signs are the first line in pneumonia diagnosis and treatment in newborn babies.

Being an open source project, NEOMON is designed to be easy reproduce-able by anyone interested. Use cases are primarily targeted for poor, hard-to-reach communities and by low-skilled care providers. i.e Conflict Zone, War-torn countries. Its Bill of Materials (BOM) are also has to be kept reasonable (MYR300 @ USD$75).

## Resources
### Hardware
* [Main Unit - Wemos D1 Mini](https://wiki.wemos.cc/products:d1:d1_mini)
* [IR Sensor - MAX30100](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/MAX30100.html)
* [Temperature Sensor - 10k NPN Thermistor](http://www.lisha.ufsc.br/teaching/esl/exercises/tempcontrol.html)
* [Button - Push-pull](https://en.wikipedia.org/wiki/Push-button)
* [Display - ST7920 Graphic LCD](http://www.lcd-module.de/eng/pdf/zubehoer/st7920_chinese.pdf)
* [LiPo Charger Board TP4056](https://www.aliexpress.com/item/5-pcs-Micro-USB-1A-Lithium-Battery-Charging-Board-Charger-Module-With-Protection/32402345380.html?spm=a2g0s.9042311.0.0.XWdevW)
* [DC Step Up Board 3V - 5V](https://www.aliexpress.com/item/DC-DC-Boost-Module-Booster-Circuit-Board-3V-to-5V-1A-Highest-Efficiency-96/32260769487.html?spm=a2g0s.9042311.0.0.XWdevW)
* [Wiring Schematics](Tutorials)

### Software
* [Main Sketch Files](Tutorials)
* [Display Library - u8g2lib by oliver](https://github.com/olikraus/u8g2)
* [Epoch Time Library - NTPClient by Fabrice Weinberg](https://github.com/arduino-libraries/NTPClient)
* [Main MCU Library - ESP8266 Esspresif](https://github.com/esp8266)
* [IR Sensor Library - MAX30100 by OXullo Intersecans](https://github.com/oxullo/Arduino-MAX30100)



### Translations (Unofficial)

* [한국어](/zziuni/d3/wiki)
* [日本語](/d3/d3/wiki/JP-Home)
* [中文手册](API--%E4%B8%AD%E6%96%87%E6%89%8B%E5%86%8C)
* [中文手册v4](https://github.com/xswei/d3js_doc)
* [简体中文](CN-Home)
* [繁體中文](TW-Home)
* [Русский](API-Reference-\(русскоязычная-версия\))
* [Türkçe](/ahmetkurnaz/d3/wiki)
* [Indonesian](/widiantonugroho/d3/wiki)
* [Português](/jeanbauer/d3/wiki)

## Installing

If you use NPM, `npm install d3`. Otherwise, download the [latest release](https://unpkg.com/d3/build/). The released bundle supports AMD, CommonJS, and vanilla environments. Create a [custom bundle using Rollup](http://bl.ocks.org/mbostock/bb09af4c39c79cffcde4) or your preferred bundler. You can also load directly from [d3js.org](https://d3js.org):

```html
<script src="https://d3js.org/d3.v4.js"></script>
```

For the minified version:

```html
<script src="https://d3js.org/d3.v4.min.js"></script>
```

You can also use the standalone D3 microlibraries. For example, [d3-selection](https://github.com/d3/d3-selection):

```html
<script src="https://d3js.org/d3-selection.v1.min.js"></script>
```

If you prefer to pin to a specific release, try [CDNJS](https://cdnjs.com/libraries/d3) or [unpkg](https://unpkg.com/d3/).

## Supported Environments

D3 supports so-called “modern” browsers, which generally means everything _except_ IE8 and older versions. D3 is tested against Firefox, Chrome, Safari, Opera, IE9+, Android and iOS. Parts of D3 may work in older browsers, as the core D3 library has minimal requirements: JavaScript and the [W3C DOM](http://www.w3.org/DOM/) API. D3 uses the [Selectors API](http://www.w3.org/TR/selectors-api/) Level 1, but you can preload [Sizzle](http://sizzlejs.com/) for compatibility. You'll need a modern browser to use [SVG](http://www.w3.org/TR/SVG/) and [CSS3 Transitions](http://www.w3.org/TR/css3-transitions/). D3 is not a compatibility layer, so if your browser doesn't support standards, you're out of luck. Sorry!

D3 also runs on [Node](http://nodejs.org/) and [web workers](http://www.whatwg.org/specs/web-apps/current-work/multipage/workers.html). To use the DOM in Node, you must provide your own DOM implementation; [JSDOM](https://github.com/tmpvar/jsdom) is recommended. To avoid defining a global `document`, pass a DOM element to d3.select or a NodeList to d3.selectAll, like so:

```js
var d3 = require("d3"),
    jsdom = require("jsdom");

var document = jsdom.jsdom(),
    svg = d3.select(document.body).append("svg");
```

## Local Development

Browsers enforce strict security permissions to prevent you from reading files out of the local file system. To develop locally, you must run a local web server rather than using file://…. Node’s [http-server](https://www.npmjs.com/package/http-server) is recommended. To install:

```
npm install -g http-server
```

To run:

```
http-server & 
```

This will start the server on <http://localhost:8080> from the current working directory.

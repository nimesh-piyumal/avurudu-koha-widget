# 🕊️ Avurudu Koha Animation Widget

A lightweight, fully interactive, and customizable flying "Koha" (Asian Koel) widget for your website to celebrate the Sinhala & Tamil New Year. 

**Developed by Nimesh Piyumal | Ceylon Net**

## ✨ Features

* **Zero Dependencies:** Pure Vanilla JS. No heavy libraries required.
* **Lightweight & Fast:** Uses SVG graphics instead of heavy images.
* **Smart Interaction:** The bird automatically detects HTML elements on your site and lands on them.
* **Fully Customizable:** Easily change the greeting text, bird size, and flight speed via a simple configuration object.

## 🚀 Quick Start (CDN)

Add the following code inside the `<body>` tag of your website, preferably right before the closing `</body>` tag.

### 1. Basic Usage
If you want to use the default settings, simply add the script:

```html
<script src="[https://cdn.jsdelivr.net/gh/nimesh-piyumal/koha.js@main/koha.min.js](https://cdn.jsdelivr.net/gh/nimesh-piyumal/koha.js@main/koha.min.js)"></script>
```

### 2. Advanced Usage (Custom Configuration)
You can customize the widget by defining the `KohaConfig` object **before** loading the script.

```html
<script>
  window.KohaConfig = {
      greetingText: "සුභ අලුත් අවුරුද්දක් වේවා!", // Text displayed on the banner
      birdSize: 150,                             // Size of the bird in pixels
      flightSpeed: 1.0,                          // Speed multiplier (lower = faster)
      targetElements: ['.my-card', 'h1', 'img']  // CSS selectors for landing spots
  };
</script>
<script src="[https://cdn.jsdelivr.net/gh/nimesh-piyumal/koha.js@main/koha.min.js](https://cdn.jsdelivr.net/gh/nimesh-piyumal/koha.js@main/koha.min.js)"></script>
```

## ⚙️ Configuration Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `greetingText` | String | `"SUBHA ALUTH AVURUDDAK WEWA!"` | The text displayed on the traditional banner. |
| `birdSize` | Number | `150` | The width and height of the bird in pixels. Auto-scales on mobile. |
| `flightSpeed` | Number | `1.0` | Multiplier for animation speed. `0.5` is twice as fast. |
| `targetElements` | Array | `['.widget', 'h1', 'img', 'article']` | Array of CSS selectors defining where the bird can perch. |

## 👨‍💻 Author

**Nimesh Piyumal**
* Company: [Ceylon Net](https://ceylonnet.com)
* GitHub: [@nimeshpiyumal](https://github.com/nimesh-piyumal)

## 📄 Terms of Use

This widget is provided **free of charge for both personal and commercial use**. However, the source code is proprietary and obfuscated to protect the intellectual property of the developer. You are welcome to use the provided CDN link on your websites.

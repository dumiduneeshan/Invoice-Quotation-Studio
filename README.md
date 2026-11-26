# 🧾 Invoice & Quotation Studio

A lightweight, privacy-first, zero-backend document generator. Built as a single, self-contained `index.html` file, this tool allows freelancers and businesses to generate professional A4-ready invoices and quotations directly in the browser. 

**No servers, no databases, no tracking.** Just pure, client-side vanilla JavaScript.

## 🚀 Key Features

* **Dual-Mode Support:** Instantly toggle between **Quotation** and **Invoice** layouts. The document automatically updates prefixes (QT- vs INV-), date fields (Valid Until vs Due Date), and signature blocks.
* **Live A4 Preview:** A real-time, pixel-perfect A4 document preview updates instantly as you type.
* **Dynamic Calculations:** Auto-calculates line items, subtotal, percentage/flat discounts, applied tax (post-discount), shipping fees, and invoice balance due. All numeric inputs are guarded against `NaN` and empty strings.
* **Smart Export Engine:** 
  * **PDF:** Generates high-quality, true-to-size PDFs.
  * **Images:** Download as high-DPI **PNG** or **JPG**.
  * **Print:** Clean `@media print` CSS ensures only the document is printed, hiding all UI panels.
* **Local Persistence:** Working state automatically saves to `localStorage`. Refresh the page without losing your data.
* **Data Privacy:** 100% client-side. Your business data, client details, and logos (converted via Base64) never leave your device.

## 🛠️ Technical Architecture

This project is intentionally built without build steps, bundlers, or npm dependencies. It relies entirely on CDNs.

* **Frontend:** HTML5, CSS3, Bootstrap 5 (CDN)
* **Logic:** Vanilla JavaScript (ES6+)
* **Export Libraries:** `html2pdf.js`, `html2canvas`

### The Export Engine (How we fixed the "Messy PDF" bug)
Standard implementations of `html2canvas` often yield squished or distorted exports when the target element is constrained by responsive CSS grids (like Bootstrap columns).

To solve this, we implemented a dedicated **Off-screen Export Engine**. When an export is triggered, the application:
1. Clones the `#paper` element.
2. Moves it to a hidden `div` (`position: fixed; left: -9999px;`).
3. Forces the clone to a strict `794px` width (A4 at 96dpi) and disables `aspect-ratio` constraints.
4. Captures the pristine, unconstrained clone at high scale (`scale: 2` for PDF, `scale: 3` for Images).
5. Destroys the temporary DOM node to prevent memory leaks.

## 📦 Installation & Usage

Because the entire application is contained within one file, installation is virtually non-existent.

1. Clone this repository:
   ```bash
   git clone https://github.com/dumiduneeshan/Invoice-Quotation-Studio.git
   cd Invoice-Quotation-Studio

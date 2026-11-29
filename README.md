<div align="center">

<img src="assets/banner.png" alt="Vọng Cảnh Y Phục (An) · Việt Phục Remix Banner" width="100%"/>

# Vọng Cảnh Y Phục (An) · Việt Phục Remix

**Digital Heritage Gallery, In-Browser Ren'Py Visual Novel & Gemini AI Fashion Co-Creation**

*Kết nối di sản cổ phục 4 triều đại Lý – Trần – Lê – Nguyễn với thời trang đương đại qua triển lãm số tương tác, Visual Novel WebAssembly và Xưởng Remix tích hợp Google Gemini 2.5.*

<br/>

<p align="center">
  <a href="https://faewon.github.io/viet-phuc-remix-and-game/"><img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0284C7.svg?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"/></a>
  <a href="https://faewon.itch.io/gameanvisualnovel"><img src="https://img.shields.io/badge/Play%20Game-Itch.io%20Wasm-FA5C5C.svg?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Play on Itch.io"/></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Gemini%20AI-2.5%20Flash%20%7C%20Pro-4285F4.svg?style=for-the-badge&logo=google&logoColor=white" alt="Gemini AI"/></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%206-61DAFB.svg?style=for-the-badge&logo=react&logoColor=black" alt="React 19 + Vite 6"/></a>
  <a href="https://www.renpy.org/"><img src="https://img.shields.io/badge/Engine-Ren'Py%20WebAssembly-B91C1C.svg?style=for-the-badge" alt="Ren'Py Wasm"/></a>
</p>

[Trải Nghiệm Trực Tuyến](#trải-nghiệm-trực-tuyến-live-demos) •
[Luồng Trải Nghiệm](#kiến-trúc-trải-nghiệm) •
[3 Trụ Cột Cốt Lõi](#ba-trụ-cột-trải-nghiệm-cốt-lõi) •
[Bộ Sưu Tập 4 Triều Đại](#phòng-trưng-bày-4-triều-đại) •
[Tech Stack](#kiến-trúc-kỹ-thuật) •
[Cài Đặt](#hướng-dẫn-cài-đặt--chạy-cục-bộ)

</div>

---

> [!IMPORTANT]
> **BẢO TỒN HAY CÁCH TÂN?**
>
> **Vọng Cảnh Y Phục · Việt Phục Remix** là hệ sinh thái văn hóa số (*Digital Heritage & Interactive Edutainment Ecosystem*) được xây dựng cho cuộc thi **AI Arena / AI Racer 2026**. Dự án giúp thế hệ trẻ vừa nắm đúng quy chuẩn cổ phục qua 4 triều đại hoàng kim (**Lý, Trần, Lê Sơ, Nguyễn**), vừa tự tin "remix" di sản vào thời trang đương đại một cách văn minh, thẩm mỹ và có căn cứ lịch sử thông qua **Visual Novel In-Browser** và **Google Gemini AI**.

---

## Trải Nghiệm Trực Tuyến (Live Demos)

| Trải Nghiệm | Liên Kết | Nền Tảng |
| :--- | :--- | :--- |
| **Triển Lãm Tương Tác & AI Remix Studio** | [faewon.github.io/viet-phuc-remix-and-game](https://faewon.github.io/viet-phuc-remix-and-game/) | GitHub Pages (React 19 + Vite 6) |
| **Visual Novel: *An — Vọng Cảnh Y Phục*** | [faewon.itch.io/gameanvisualnovel](https://faewon.itch.io/gameanvisualnovel) | Itch.io (Ren'Py WebAssembly / HTML5) |
| **Mã Nguồn Visual Novel (Ren'Py)** | [lenguyenthuha/ai-racer-2026-round-1](https://github.com/lenguyenthuha/ai-racer-2026-round-1) | Python / Ren'Py Engine |

---

## Kiến Trúc Trải Nghiệm

```mermaid
flowchart LR
    Gallery["1. Phòng Triển Lãm 4 Triều Đại<br/>(Lý · Trần · Lê Sơ · Nguyễn)"] -- "Nhập vai tìm hiểu gốc rễ" --> VN["2. Visual Novel: An<br/>(4 Chương · 5 Kết Thúc · Wasm)"]
    VN -- "Đúc kết triết lý di sản" --> Studio["3. Xưởng Việt Phục Remix<br/>(Streetwear · Cyberpunk · Minimalist)"]
    Studio -- "Gemini 2.5 AI + LORE.md" --> Output["Tác Phẩm Thời Trang Đương Đại<br/>(Phân tích văn hóa & Curatorial Statement)"]
```

---

## Ba Trụ Cột Trải Nghiệm Cốt Lõi

| 1 · Phòng Trưng Bày Số | 2 · Visual Novel *"An"* | 3 · Xưởng Remix Gemini AI |
| :--- | :--- | :--- |
| • Phom dáng, kết cấu, hoa văn 4 triều đại<br/>• Bóc tách cổ áo, tay thụng, thân áo, đai lưng<br/>• Chú giải mỹ học lịch sử trực quan<br/>• Timeline tương tác & hiệu ứng Framer Motion | • Hóa thân thành An (nhà thiết kế trẻ, Hà Nội 2026)<br/>• **4 Chương** xuyên không gặp nghệ nhân cổ xưa<br/>• **5 Kết thúc (Endings)** theo lựa chọn người chơi<br/>• Chạy trực tiếp trên trình duyệt (Wasm, Save/Load) | • Kết hợp cổ phục với *Streetwear, Cyberpunk, Avant-garde, Minimalist, Haute Couture*<br/>• Phân tích tương thích & ranh giới văn hóa<br/>• Đề xuất phối màu ngũ hành & chất liệu<br/>• Sinh *Curatorial Statement* chống Hallucination |

### Phòng Trưng Bày 4 Triều Đại

<div align="center">
  <table>
    <tr>
      <td width="25%" align="center">
        <img src="src/assets/images/garment_ly_dynasty_1791359677461.jpg" alt="Cổ phục Nhà Lý" width="100%"/>
        <br/><sub><b>Nhà Lý (1009–1225)</b><br/>Áo Giao Lĩnh thanh tao, hoa sen & lá đề gốm</sub>
      </td>
      <td width="25%" align="center">
        <img src="src/assets/images/garment_tran_dynasty_1791359689564.jpg" alt="Cổ phục Nhà Trần" width="100%"/>
        <br/><sub><b>Nhà Trần (1225–1400)</b><br/>Áo Viên Lĩnh cổ tròn, Hào khí Đông A</sub>
      </td>
      <td width="25%" align="center">
        <img src="src/assets/images/garment_le_dynasty_1791359700042.jpg" alt="Cổ phục Nhà Lê Sơ" width="100%"/>
        <br/><sub><b>Nhà Lê Sơ (1428–1527)</b><br/>Quy củ, thêu rồng phượng & mây tản</sub>
      </td>
      <td width="25%" align="center">
        <img src="src/assets/images/garment_nguyen_dynasty_1791359710243.jpg" alt="Cổ phục Nhà Nguyễn" width="100%"/>
        <br/><sub><b>Nhà Nguyễn (1802–1945)</b><br/>Áo Nhật Bình cổ ngũ sắc & bát bửu</sub>
      </td>
    </tr>
  </table>
</div>

---

## Kiến Trúc Kỹ Thuật

| Phân Hệ | Công Nghệ Sử Dụng | Vai Trò |
| :--- | :--- | :--- |
| **Frontend Web** | React 19, TypeScript, Vite 6, Tailwind CSS v4, Framer Motion | Giao diện triển lãm số, timeline tương tác và chuyển động mượt mà |
| **Game Engine** | Ren'Py Engine (Python) → Emscripten / WebAssembly (Wasm) | Visual Novel chạy trực tiếp in-browser qua iframe sandbox |
| **Generative AI** | Google Gemini API (`@google/genai`) | Cố vấn văn hóa, phân tích tương thích và đồng sáng tạo thiết kế |
| **Knowledge Base** | Domain-Specific Lore (`src/data/eras.ts`) | Dữ liệu neo chuẩn lịch sử 4 triều đại giảm thiểu hallucination |
| **Hosting & CI/CD** | GitHub Actions, GitHub Pages, Itch.io CDN | Tự động hóa build và triển khai liên tục |

---

## Hướng Dẫn Cài Đặt & Chạy Cục Bộ

### Yêu Cầu Tiên Quyết
- **Node.js** `>= 18.x` & **npm** `>= 9.x`
- Gemini API Key từ [Google AI Studio](https://aistudio.google.com/)

### Khởi Chạy Local

```bash
git clone https://github.com/Faewon/viet-phuc-remix-and-game.git
cd viet-phuc-remix-and-game
npm install
```

Tạo file `.env` tại thư mục gốc (tham khảo [`.env.example`](.env.example)):

```env
VITE_GEMINI_API_KEY="your_gemini_api_key_here"
```

Chạy máy chủ phát triển hoặc build production:

```bash
npm run dev     # Mở http://localhost:5173/
npm run build   # Build bản production
```

---

## Cấu Trúc Thư Mục

```text
viet-phuc-remix-and-game/
|-- assets/
|   `-- banner.png                    # README hero banner
|-- .github/workflows/
|   `-- deploy.yml                    # CI/CD tự động deploy GitHub Pages
|-- src/
|   |-- assets/images/                # Tư liệu cổ phục 4 triều đại (Lý, Trần, Lê, Nguyễn)
|   |-- components/
|   |   |-- ExhibitionRoom.tsx        # Phòng triển lãm số tương tác
|   |   |-- GameInstallationRoom.tsx  # Tích hợp Visual Novel An (Itch.io Wasm)
|   |   |-- RemixRoom.tsx             # Xưởng sáng tạo Việt Phục Remix (Gemini AI)
|   |   |-- GarmentViewer.tsx         # Trình xem chi tiết cấu trúc trang phục
|   |   |-- HistoricalStory.tsx       # Chú giải lịch sử & mỹ học
|   |   `-- TimelineRail.tsx          # Thanh điều hướng 4 triều đại
|   |-- data/eras.ts                  # Dữ liệu chuẩn lịch sử 4 triều đại
|   `-- App.tsx                       # Ứng dụng chính
|-- .env.example                      # Mẫu cấu hình VITE_GEMINI_API_KEY
|-- package.json                      # React 19, Vite 6, TypeScript, Tailwind v4
`-- README.md                         # Tài liệu dự án
```

---

## Đội Ngũ Phát Triển & Giấy Phép

- **Faewon (Khai Hoang):** Kiến trúc hệ thống Web, tích hợp Gemini AI, tối ưu hóa giao diện và cấu hình CI/CD Deployment.
- **Lê Nguyễn Thu Hà (`lenguyenthuha`):** Biên kịch Visual Novel *An*, nghiên cứu lịch sử cổ phục 4 triều đại, thiết kế nhân vật và lập trình kịch bản Ren'Py.

Dự án được xây dựng cho **AI Arena / AI Racer 2026** với mục đích giáo dục, tôn vinh và lan tỏa di sản văn hóa Việt Nam.

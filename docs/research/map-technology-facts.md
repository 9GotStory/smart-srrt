# ข้อเท็จจริงด้านเทคโนโลยีสำหรับแผนที่: ไลบรารี ผู้ให้บริการแผนที่ฐานและภาพถ่ายดาวเทียม พิกัดหมู่บ้าน การเก็บพิกัดบ้าน การคำนวณระยะ และข้อจำกัดของการ deploy

วันที่ค้นคว้า: 7 ธันวาคม 2569 (ค.ศ. 2026) เอกสารนี้เป็นผลการค้นคว้า ไม่ใช่ข้อกำหนดของระบบ ไม่ใช่คำแนะนำทางกฎหมาย และไม่เสนอว่าควรเลือกทางใด รุ่นของไลบรารี ราคา และข้อตกลงเป็นของวันที่ค้นคว้า มาตรฐานของงานควบคุมโรค (เช่น ที่มาของรัศมี 100 เมตร) อยู่นอกขอบเขตของเอกสารนี้ ดู [`dengue-pack-facts.md`](dengue-pack-facts.md)

**สรุป** (1) ไลบรารีแผนที่สองตัวหลักใช้ได้โดยไม่มีค่าใช้จ่าย: Leaflet 1.9.4 (BSD-2-Clause, ไฟล์ JS 42 KB หลัง gzip) วาดวงกลมด้วยรัศมีเป็นเมตรได้ในตัว ส่วน MapLibre GL JS 6.21.0 (BSD-3-Clause, ราว 302 KB บวก worker 150 KB หลัง gzip) มี `circle-radius` เป็นพิกเซล ตัวอย่างทางการวาดรัศมีจริงด้วยรูปหลายเหลี่ยมจาก Turf.js ตัวห่อสำหรับ React ชื่อ react-leaflet 5.0.0 ใช้สัญญาอนุญาต Hippocratic License 2.1 ไม่ใช่ MIT หรือ BSD (2) แผนที่ถนนของ OpenStreetMap ใช้ได้โดยไม่มี key และไม่มีค่าใช้จ่าย แต่ "there is no SLA or guarantee" นโยบายสั่งว่า "Do not submit personal or confidential data to our services" และในอำเภอสอง OpenStreetMap มีอาคารที่วาดไว้เพียง 37 หลัง แผนที่ถนนจึงไม่แสดงตัวบ้าน (3) ภาพถ่ายดาวเทียม: Esri World Imagery มีภาพความละเอียด 0.34 ถึง 0.46 เมตรในอำเภอสอง (ถ่ายปี 2562 และ 2569 ที่จุดที่ตรวจ) แต่สรุปข้อตกลงของ Esri กำหนดว่า "If you do not have Esri software, you must purchase an ArcGIS Online subscription" หรือใช้ผ่าน ArcGIS Location Platform ซึ่งต้องมีบัญชีและ access token (ตารางราคา: basemap tiles "2M free then $0.15 per 1,000 tiles") Google Maps JavaScript API ต้องมี API key และโปรเจกต์ที่เปิด billing ใช้ฟรี 10,000 map load ต่อเดือน เกินนั้น $7.00 ต่อ 1,000 และข้อตกลงห้าม "trace or digitize ... building outlines" จากภาพดาวเทียม และกำหนดให้แอปมี Terms of Use กับ Privacy Policy ที่เปิดสาธารณะ Longdo Map มีชั้นภาพดาวเทียม ใช้ฟรีต่ำกว่า 800,000 map transaction ต่อเดือน ต้องมีบัญชีและ key ที่ผูกกับ URL GISTDA Sphere API ข้อตกลงระบุว่าคิดค่าบริการแบบเครดิตเติมล่วงหน้า อ่านหน้าราคาไม่ได้ (4) การเก็บ vector tile เองด้วย PMTiles: ข้อมูลแผนที่ฐานของกรอบอำเภอสองมีขนาดราว 3.5 MiB และของกรอบจังหวัดแพร่ราว 18.6 MiB (คำนวณเอง) ต่ำกว่าเพดาน 25 MiB ต่อไฟล์ของ Cloudflare Pages แต่เอกสารของ Cloudflare ระบุว่า "Pages returns 200 responses for HTTP range requests" ซึ่งโค้ดของ pmtiles ปฏิเสธ จึงต้องวางบน R2 หรือที่เก็บอื่นที่รองรับ range ชุดนี้เป็นแผนที่ถนนจาก OpenStreetMap ไม่มีภาพถ่าย (5) **พิกัดหมู่บ้านมีจากแหล่งทางการ**: ชุดข้อมูล "ข้อมูลที่ตั้งและสภาพทั่วไปของหมู่บ้านใน 76 จังหวัด" ของกรมการปกครองบน data.go.th มีไฟล์ของจังหวัดแพร่ 726 แถว อำเภอสอง 85 แถว ทุกแถวมีรหัสหมู่บ้าน 8 หลัก (`mcode`) กับ `oct_side15_lat` และ `oct_side15_lon` พจนานุกรมข้อมูลว่างเปล่า จึงไม่ทราบว่าพิกัดหมายถึงจุดใดของหมู่บ้าน หนึ่งแถว (`54060505`) อยู่นอกกรอบอำเภอ และ 4 จุดอยู่ห่างจากจุดของหมู่บ้านอื่นไม่ถึง 50 เมตร OpenStreetMap มีจุดหมู่บ้านในอำเภอสอง 35 จุด ไม่มีรหัสหมู่บ้าน ไม่พบขอบเขตหมู่บ้านแบบรูปหลายเหลี่ยมจากแหล่งทางการ ขอบเขตตำบลมีที่ HDX (ที่มา กรมแผนที่ทหาร สัญญาอนุญาต CC BY-IGO) (6) Geolocation API ใช้ได้เฉพาะหน้า HTTPS และต้องได้รับอนุญาตจากผู้ใช้ ค่า `accuracy` เป็นรัศมีที่ระดับความเชื่อมั่นร้อยละ 68 GPS.gov ระบุว่าโทรศัพท์ "typically accurate to within a 4.9 m (16 ft.) radius under open sky" และ "accuracy worsens near buildings, bridges, and trees" (7) ลิงก์ Google Maps URLs ไม่ต้องใช้ key เปิดจุดพิกัดและภาพดาวเทียมได้ เอกสารไม่มีพารามิเตอร์สำหรับวาดวงกลมหรือรัศมี (8) การคำนวณระยะด้วยสูตร haversine ที่ละติจูดของอำเภอสองคลาดจากทรงรี WGS84 ไม่เกิน 0.46 เมตรที่ระยะ 100 เมตร (คำนวณเอง) น้อยกว่าความคลาดของ GPS หลายเท่า อ่านไม่ได้: หน้าราคาของ GISTDA Sphere และหน้าราคาของ NOSTRA ไม่พบ: เอกสารทางการของรูปแบบลิงก์แชร์ของ Google Maps และตัวเลขความแม่นยำของโทรศัพท์ในสภาพหมู่บ้าน

## 1. แหล่งข้อมูล

วิธีอ่าน: ทุกแหล่งอ่านเมื่อ 7 ธันวาคม 2569 มีสามวิธี (ก) "ดาวน์โหลด" หมายถึงดาวน์โหลดด้วย `curl` แล้วอ่านข้อความหรือ JSON เอง ข้อความที่ยกจากแหล่งกลุ่มนี้ตรวจกับไฟล์ที่ดาวน์โหลดแล้ว (ข) "เครื่องมืออ่านเว็บ" หมายถึงให้เครื่องมืออ่านหน้าแล้วคัดข้อความออกมา ข้อความที่ยกจากแหล่งกลุ่มนี้ไม่ได้ตรวจซ้ำกับต้นฉบับทีละคำ เว้นแต่ระบุว่าตรวจแล้ว (ค) "คำนวณเอง" หมายถึงตัวเลขที่ได้จากการวัดหรือคำนวณกับไฟล์ที่ดาวน์โหลด ไม่ใช่ตัวเลขที่แหล่งระบุ การค้นเว็บใช้เพื่อหาที่อยู่ของเอกสารเท่านั้น การค้นคว้านี้ไม่ได้สมัครบริการใด ไม่ได้สร้าง key ไม่ได้เรียก API ที่ต้องมีบัญชี และไม่ได้ทดลองแสดงแผนที่จริงในเบราว์เซอร์ ข้อความภาษาอังกฤษยกตามต้นฉบับ

### 1.1 ไลบรารี

| รหัส | แหล่ง | URL | วิธีอ่าน |
|---|---|---|---|
| M1 | npm registry: ข้อมูลของ `leaflet`, `maplibre-gl`, `react-leaflet`, `react-map-gl`, `@vis.gl/react-maplibre`, `pmtiles`, `protomaps-leaflet`, `@turf/distance`, `geolib`, `open-location-code` | `https://registry.npmjs.org/<ชื่อแพ็กเกจ>` | ดาวน์โหลด อ่าน `dist-tags`, วันเผยแพร่, `license`, `peerDependencies` |
| M2 | GitHub Releases ของ `Leaflet/Leaflet`, `maplibre/maplibre-gl-js`, `PaulLeCam/react-leaflet`, `visgl/react-map-gl` | `https://api.github.com/repos/<repo>/releases` | ดาวน์โหลด อ่าน 5 รายการล่าสุด |
| M3 | ไฟล์ที่เผยแพร่ในแพ็กเกจ npm ผ่าน unpkg | `https://unpkg.com/<แพ็กเกจ>@<รุ่น>/dist/...` | ดาวน์โหลด แล้ววัดขนาดไฟล์และขนาดหลัง `gzip -9` (คำนวณเอง) |
| M4 | หน้าแรกของ Leaflet | `https://leafletjs.com/` | เครื่องมืออ่านเว็บ |
| M5 | Leaflet API reference (หน้าระบุว่า "This reference reflects Leaflet 2.0.0-beta.6, a prerelease of Leaflet 2.0.") | `https://leafletjs.com/reference.html` | เครื่องมืออ่านเว็บ อ่านได้ 100,000 ตัวอักษรแรกจาก 500,142 |
| M6 | ซอร์สของ Leaflet 1.9.4: `src/layer/vector/Circle.js` และ `src/geo/crs/CRS.Earth.js` | `https://unpkg.com/leaflet@1.9.4/src/...` | ดาวน์โหลด |
| M7 | MapLibre GL JS documentation หน้า Introduction | `https://maplibre.org/maplibre-gl-js/docs/` | เครื่องมืออ่านเว็บ และดาวน์โหลดเพื่อตรวจข้อความเรื่อง worker |
| M8 | MapLibre ตัวอย่าง "Draw a Circle" | `https://maplibre.org/maplibre-gl-js/docs/examples/draw-a-circle/` | เครื่องมืออ่านเว็บ |
| M9 | MapLibre Style Spec หน้า Layers | `https://maplibre.org/maplibre-style-spec/layers/` | เครื่องมืออ่านเว็บ อ่านได้ 100,000 ตัวอักษรแรกจาก 153,482 |
| M10 | MapLibre API: class `LngLat` | `https://maplibre.org/maplibre-gl-js/docs/API/classes/LngLat/` | เครื่องมืออ่านเว็บ |
| M11 | React Leaflet: หน้า Installation (v5.x) และไฟล์ `LICENSE.md` ใน repository | `https://react-leaflet.js.org/docs/start-installation/` และ `https://raw.githubusercontent.com/PaulLeCam/react-leaflet/master/LICENSE.md` | หน้าเอกสาร: เครื่องมืออ่านเว็บ ไฟล์สัญญาอนุญาต: ดาวน์โหลด อ่านส่วนหัว |
| M12 | Turf.js: `distance` (หน้าระบุ "Version: 7.5.1") | `https://turfjs.org/docs/api/distance` | เครื่องมืออ่านเว็บ |

### 1.2 ผู้ให้บริการแผนที่ฐานและภาพถ่าย

| รหัส | แหล่ง | URL | วิธีอ่าน |
|---|---|---|---|
| M13 | OpenStreetMap Foundation: Tile Usage Policy | `https://operations.osmfoundation.org/policies/tiles/` | เครื่องมืออ่านเว็บ และดาวน์โหลดเพื่อตรวจข้อความที่ยก หน้าไม่แสดงวันที่แก้ไข |
| M14 | OpenStreetMap Foundation: Privacy Policy (แก้ไขล่าสุด 25 มกราคม 2026) | `https://osmfoundation.org/wiki/Privacy_Policy` | เครื่องมืออ่านเว็บ |
| M15 | OpenStreetMap: Copyright and License | `https://www.openstreetmap.org/copyright` | เครื่องมืออ่านเว็บ |
| M16 | OpenStreetMap Foundation: Licence and Legal FAQ | `https://osmfoundation.org/wiki/Licence/Licence_and_Legal_FAQ` | เครื่องมืออ่านเว็บ |
| M17 | Esri: รายการ "World Imagery" (ข้อมูลของ item, แก้ไข 24 พฤศจิกายน 2026) | `https://www.arcgis.com/sharing/rest/content/items/10df2279f9684e4a9f6a7f08febac2a9?f=json` | เครื่องมืออ่านเว็บ |
| M18 | Esri: "Frequently asked questions about items owned by Esri in ArcGIS Online" (PDF 1 หน้า "Last Updated: April 21, 2025") ซึ่งลิงก์ "View Summary" ของ [M17] ชี้ไป | `https://www.esri.com/content/dam/arcgisonline/docs/tou_summary.pdf` | ดาวน์โหลด สกัดข้อความด้วย `pdftotext` อ่านทั้งหน้า |
| M19 | Esri: ข้อมูลของบริการ World Imagery MapServer และคำสั่ง `identify` ที่สามจุดในอำเภอสอง | `https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer?f=json` | ดาวน์โหลด ไม่ได้ขอแผ่นภาพ |
| M20 | Esri: ArcGIS Location Platform pricing | `https://location.arcgis.com/pricing/` | เครื่องมืออ่านเว็บ และดาวน์โหลดเพื่อตรวจแถว Basemap tiles |
| M21 | Esri: Introduction to the Static Basemap Tiles service | `https://developers.arcgis.com/documentation/mapping-and-location-services/mapping/basemaps/introduction-static-basemap-tiles-service/` | เครื่องมืออ่านเว็บ |
| M22 | Google Maps Platform: core services pricing list ("Last updated 2026-11-19 UTC") | `https://developers.google.com/maps/billing-and-pricing/pricing` | ดาวน์โหลด อ่านแถวที่อ้าง |
| M23 | Google Maps Platform: billing and pricing overview ("Last updated 2026-11-19 UTC") | `https://developers.google.com/maps/billing-and-pricing/overview` | ดาวน์โหลด |
| M24 | Google Maps Platform: Get started ("Last updated 2026-11-19 UTC") | `https://developers.google.com/maps/get-started` | ดาวน์โหลด อ่านส่วนต้น |
| M25 | Maps JavaScript API: Usage and billing ("Last updated 2026-11-19 UTC") | `https://developers.google.com/maps/documentation/javascript/usage-and-billing` | ดาวน์โหลด |
| M26 | Google Maps Platform Terms of Service (หน้าแสดง "Last modified August 26, 2026") | `https://cloud.google.com/maps-platform/terms` | ดาวน์โหลด อ่านข้อ 2, 3.2, 4.4 และนิยามที่อ้าง |
| M27 | Google Maps Platform Service Specific Terms (หน้าแสดง "Last modified November 24, 2026") | `https://cloud.google.com/maps-platform/terms/maps-service-terms` | ดาวน์โหลด อ่านข้อ 3, 6 และ 7 |
| M28 | Maps JavaScript API: Policies and attributions ("Last updated 2026-11-24 UTC") | `https://developers.google.com/maps/documentation/javascript/policies` | ดาวน์โหลด อ่านส่วนต้นและหัวข้อ Data storage, caching, and scraping |
| M29 | Longdo Map API Terms of Use (Metamedia Technology) | `https://map.longdo.com/api/terms/` | ดาวน์โหลด อ่านทั้งหน้า หน้าไม่แสดงวันที่ |
| M30 | Longdo Map: หน้าค่าบริการ | `https://map.longdo.com/products/pricing` | ดาวน์โหลด |
| M31 | Longdo Map API Reference (v3) รายการ `Layers` | `https://api.longdo.com/map3/doc.html` | ดาวน์โหลด อ่านรายการชั้นแผนที่ |
| M32 | GISTDA: Terms of Service for GISTDA sphere | `https://sphere.gistda.or.th/terms` | ดาวน์โหลด |
| M33 | GISTDA: sphere API terms | `https://sphere.gistda.or.th/terms-api/` | ดาวน์โหลด อ่านข้อ 1 และข้อ 2.3 |
| M34 | MapTiler: Pricing | `https://www.maptiler.com/cloud/pricing/` | เครื่องมืออ่านเว็บ |
| M35 | Stadia Maps: Pricing และ Authentication | `https://stadiamaps.com/pricing/` และ `https://docs.stadiamaps.com/authentication/` | เครื่องมืออ่านเว็บ |
| M36 | Mapbox: Pricing | `https://www.mapbox.com/pricing` | เครื่องมืออ่านเว็บ |
| M37 | Protomaps Docs: Basemap Downloads, Getting Started, pmtiles CLI, Cloud Storage, Deploy on Cloudflare, PMTiles for MapLibre GL | `https://docs.protomaps.com/` (หน้า `basemaps/downloads`, `guide/getting-started`, `pmtiles/cli`, `pmtiles/cloud-storage`, `deploy/cloudflare`, `pmtiles/maplibre`) | เครื่องมืออ่านเว็บ |
| M38 | Protomaps: รายการ build รายวัน และไฟล์ `20261206.pmtiles` | `https://build-metadata.protomaps.dev/builds.json` และ `https://build.protomaps.com/20261206.pmtiles` | ดาวน์โหลดรายการ แล้วอ่านส่วนหัวและสารบัญของไฟล์ด้วย HTTP Range (คำนวณเอง ดูข้อ 3.9) |
| M39 | ซอร์สของ `pmtiles` 4.5.0 (`dist/esm/index.js`) | `https://unpkg.com/pmtiles@4.5.0/dist/esm/index.js` | ดาวน์โหลด อ่านคลาส `FetchSource` |

### 1.3 พิกัดหมู่บ้านและขอบเขต

| รหัส | แหล่ง | URL | วิธีอ่าน |
|---|---|---|---|
| M40 | data.go.th: API ค้นชุดข้อมูล (CKAN `package_search`) และรายการสัญญาอนุญาต (`license_list`) | `https://data.go.th/api/3/action/package_search` | ดาวน์โหลด คำค้นอยู่ในข้อ 4.4 |
| M41 | กรมการปกครอง: ชุดข้อมูล `gis-01` "ข้อมูลที่ตั้งและสภาพทั่วไปของหมู่บ้านใน 76 จังหวัด" ประกอบด้วยระเบียนของชุดข้อมูลบน data.go.th ระเบียนบน `catalog.dopa.go.th` ไฟล์ของจังหวัดแพร่ (JSON 1,824,244 ไบต์ แก้ไข 9 มิถุนายน 2025) และไฟล์ `data_dictionary.json` | `https://data.go.th/dataset/gis-01` และ `https://catalog.dopa.go.th/dataset/705402d4-2715-4ece-9166-22b54c6c3476` | ดาวน์โหลด อ่านไฟล์ของจังหวัดแพร่ทั้งไฟล์ด้วยสคริปต์ เซิร์ฟเวอร์ `catalog.dopa.go.th` ไม่ส่งใบรับรองตัวกลาง จึงดาวน์โหลดใบรับรองตัวกลางจากที่อยู่ที่ใบรับรองของเซิร์ฟเวอร์ระบุ ตรวจกับรายการ root ของเครื่องว่าถูกต้อง แล้วจึงเชื่อมต่อโดยยังตรวจใบรับรองครบ |
| M42 | กรมการปกครอง: ชุดข้อมูล "ข้อมูลพิกัด LAT/LONG ที่ตั้งตำบล" | `https://data.go.th/dataset/item_c6d42e1b-3219-47e1-b6b7-dfe914f27910` | ดาวน์โหลดเฉพาะระเบียนของชุดข้อมูล ไม่ได้เปิดไฟล์ `tambon.xlsx` |
| M43 | สำนักงานพัฒนารัฐบาลดิจิทัล: Terms and Conditions for DGA Open Government License ฉบับภาษาอังกฤษ (ไฟล์ลงวันที่ 4 มิถุนายน 2021) | ลิงก์ "ดาวน์โหลดภาษาอังกฤษ" ในหน้า `https://data.go.th/pages/dga-open-government-license` | ดาวน์โหลด สกัดข้อความด้วย `pdftotext` อ่านหน้า 1 ถึง 3 |
| M44 | HDX: "Thailand - Subnational Administrative Boundaries" (COD-AB, แก้ไข 26 มกราคม 2026) | `https://data.humdata.org/dataset/cod-ab-tha` | ดาวน์โหลดระเบียนผ่าน API ไม่ได้ดาวน์โหลดไฟล์ขอบเขต |
| M45 | OpenStreetMap ผ่าน Overpass API (ข้อมูล ณ `2026-12-07T07:11:19Z` ถึง `07:16:20Z`) | `https://overpass-api.de/api/interpreter` | ดาวน์โหลด คำสั่งอยู่ในข้อ 4.2 ใช้ User-Agent ทั่วไป |

### 1.4 การเก็บพิกัด ลิงก์แผนที่ และความแม่นยำ

| รหัส | แหล่ง | URL | วิธีอ่าน |
|---|---|---|---|
| M46 | MDN: Geolocation API และ `GeolocationCoordinates.accuracy` | `https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API` และ `.../GeolocationCoordinates/accuracy` | เครื่องมืออ่านเว็บ |
| M47 | W3C: Geolocation ("W3C Candidate Recommendation Draft" ลงวันที่ 18 November 2026) | `https://www.w3.org/TR/geolocation/` | เครื่องมืออ่านเว็บ อ่านได้ 100,000 ตัวอักษรแรกจาก 129,787 |
| M48 | Android Developers: class `android.location.Location` | `https://developer.android.com/reference/android/location/Location` | เครื่องมืออ่านเว็บ อ่าน `getAccuracy()` และ `distanceTo()` |
| M49 | GPS.gov: GPS Accuracy | `https://www.gps.gov/gps-accuracy` (ที่อยู่เดิม `/systems/gps/performance/accuracy/` ตอบ 404) | ดาวน์โหลด |
| M50 | Google Maps Platform: Maps URLs ("Last updated 2026-12-02 UTC") | `https://developers.google.com/maps/documentation/urls/get-started` | ดาวน์โหลด อ่านและค้นคำทั้งหน้า |
| M51 | Apple Developer: Adopting unified Maps URLs | `https://developer.apple.com/documentation/mapkit/unified-map-urls` | เครื่องมืออ่านเว็บ (ฉบับ JSON ของหน้าเดียวกัน) |
| M52 | Google Maps Platform: Maps Embed API, Get started | `https://developers.google.com/maps/documentation/embed/get-started` | เครื่องมืออ่านเว็บ |
| M53 | Google: Open Location Code (Plus Codes) `README.md` | `https://github.com/google/open-location-code/blob/main/README.md` | เครื่องมืออ่านเว็บ |
| M54 | Google Maps Help: หน้าเรื่องตำแหน่งปัจจุบัน | `https://support.google.com/maps/answer/2839911` | เครื่องมืออ่านเว็บ |

### 1.5 การ deploy

| รหัส | แหล่ง | URL | วิธีอ่าน |
|---|---|---|---|
| M55 | Cloudflare Pages: Limits | `https://developers.cloudflare.com/pages/platform/limits/` | เครื่องมืออ่านเว็บ และดาวน์โหลดเพื่อตรวจตัวเลขขนาดไฟล์และจำนวนไฟล์ |
| M56 | Cloudflare Pages: Headers | `https://developers.cloudflare.com/pages/configuration/headers/` | เครื่องมืออ่านเว็บ |
| M57 | Cloudflare Pages: Serving Pages | `https://developers.cloudflare.com/pages/configuration/serving-pages/` | เครื่องมืออ่านเว็บ และดาวน์โหลดเพื่อตรวจประโยคเรื่อง range |
| M58 | Cloudflare R2: Pricing | `https://developers.cloudflare.com/r2/pricing/` | เครื่องมืออ่านเว็บ |
| M59 | Apps Script: Maps Service และ class `Maps` | `https://developers.google.com/apps-script/reference/maps` และ `.../maps/maps` | เครื่องมืออ่านเว็บ |
| M60 | Apps Script: Quotas for Google Services | `https://developers.google.com/apps-script/guides/services/quotas` | เครื่องมืออ่านเว็บ |

## 2. คำถามที่ 1: ไลบรารีแผนที่สำหรับ React

### 2.1 รุ่น วันเผยแพร่ สัญญาอนุญาต และขนาด

ขนาดเป็นของไฟล์ที่แพ็กเกจเผยแพร่ วัดเอง [M3] ไม่ใช่ขนาดหลังรวมเข้ากับแอปด้วย Vite ซึ่งไม่ได้วัด

| แพ็กเกจ | รุ่นที่ tag `latest` และวันเผยแพร่ [M1, M2] | สัญญาอนุญาต [M1] | ขนาดไฟล์ (ไบต์) และหลัง gzip [M3] | หมายเหตุ |
|---|---|---|---|---|
| `leaflet` | 1.9.4 (18 พฤษภาคม 2023) | BSD-2-Clause | `leaflet.js` 147,552 และ 42,375 `leaflet.css` 14,806 และ 3,553 | ไม่มี dependency รุ่น 2.0 ยังเป็นรุ่นก่อนเผยแพร่: tag `beta` คือ 2.0.0-beta.6 (3 ธันวาคม 2026) `leaflet.js` 148,620 และ 42,774 เอกสารอ้างอิงบนเว็บไซต์เป็นของรุ่น 2.0.0-beta.6 แล้ว [M5] |
| `maplibre-gl` | 6.21.0 (4 ธันวาคม 2026) | BSD-3-Clause | `maplibre-gl.mjs` 1,124,871 และ 302,348 `maplibre-gl-worker.mjs` 524,310 และ 150,399 `maplibre-gl.css` 71,596 และ 10,204 | สายรุ่น 5 ยังออกอยู่: tag `latest-5` คือ 5.24.1 (11 พฤศจิกายน 2026) `maplibre-gl.js` ไฟล์เดียว 1,058,059 และ 275,589 |
| `react-leaflet` | 5.0.0 (14 ธันวาคม 2024) | Hippocratic-2.1 | ไม่ได้วัด (ไฟล์ย่อยหลายไฟล์ ไฟล์ละไม่กี่ร้อยไบต์ถึง 3 KB) | peer: `react` ^19.0.0, `react-dom` ^19.0.0, `leaflet` ^1.9.0 tag `next` คือ 6.0.0-beta.1 (29 พฤศจิกายน 2026) |
| `react-map-gl` | 8.1.3 (2 กันยายน 2026) | MIT | ไม่ได้วัด | ขึ้นกับ `@vis.gl/react-mapbox` และ `@vis.gl/react-maplibre` รุ่นเดียวกัน |
| `@vis.gl/react-maplibre` | 8.1.3 (2 กันยายน 2026) | MIT | `dist/index.cjs` 45,017 และ 10,763 | peer: `maplibre-gl` >=4.0.0, `react` >=16.3.0 |
| `pmtiles` | 4.5.0 (10 สิงหาคม 2026) | BSD-3-Clause | `dist/pmtiles.js` 20,229 และ 7,975 | ตัวอ่านไฟล์ PMTiles ในเบราว์เซอร์ |
| `protomaps-leaflet` | 5.1.0 (18 มิถุนายน 2025) | BSD-3-Clause | ไม่ได้วัด | วาด vector tile บน Leaflet |
| `@turf/distance` | 7.5.1 (1 ธันวาคม 2026) | MIT | ไม่ได้วัด | |
| `geolib` | 4.0.2 (7 พฤศจิกายน 2026) | MIT | ไม่ได้วัด | |

หน้าแรกของ Leaflet เขียนว่า "Weighing just about 40 KB of JS, it has all the mapping features most developers ever need." [M4] ซึ่งตรงกับขนาดหลัง gzip ที่วัดได้

**สัญญาอนุญาตของ react-leaflet** ไฟล์ `LICENSE.md` ขึ้นต้นว่า "Copyright 2020-present Paul Le Cam and contributors (“Licensor”)" และ "Hippocratic License Version Number: 2.1." ย่อหน้า Purpose เขียนว่าให้สิทธิ์ "if consistent with Human Rights Laws and Human Rights Principles" [M11] GitHub จัดประเภทสัญญาอนุญาตของ repository นี้เป็น "Other" [M2] ไม่ได้อ่านเงื่อนไขทั้งฉบับ Leaflet ใช้กับ React ได้โดยไม่ผ่าน react-leaflet แต่ไม่ได้ค้นว่าเอกสารของ Leaflet แนะนำวิธีใด

### 2.2 การวาดวงกลมด้วยรัศมีเป็นเมตร

- **Leaflet** มี `L.circle` ซึ่งรัศมีเป็นเมตร ซอร์สของรุ่น 1.9.4 เขียนว่า "@option radius: Number; Radius of the circle, in meters." และตัวอย่าง `L.circle([50.5, 30.5], {radius: 200}).addTo(map);` [M6] แพ็กเกจ react-leaflet มีไฟล์ `lib/Circle.js` [M3]
- **MapLibre GL JS** ชั้นชนิด `circle` มี `circle-radius` ซึ่งเอกสารระบุว่า "Units in pixels." และไม่มีวิธีกำหนดรัศมีเป็นเมตรในส่วนที่อ่าน [M9] ตัวอย่างทางการ "Draw a Circle" ("Draw a radius to approximate a location with Turf.js") สร้างรูปหลายเหลี่ยม 64 ด้านด้วย `turf.circle(radiusCenter, radius, options)` โดย `units: 'kilometers'` แล้วแสดงเป็นแหล่งข้อมูล GeoJSON ด้วยชั้น `fill` และ `line` [M8]

### 2.3 การแสดงผลและการใช้บนโทรศัพท์

- Leaflet: หน้าแรกเขียนว่า "It works efficiently across all major desktop and mobile platforms", "Mouse, touch and pen support" และ "Zoom with the wheel, pinch, double tap or shift-drag" [M4] เมธอด `locate` ของแผนที่ "Tries to locate the user using the Geolocation API" [M5] ข้อความเหล่านี้มาจากเว็บไซต์ที่ปัจจุบันบรรยายรุ่น 2.0 beta ไม่ได้อ่านเอกสารอ้างอิงของรุ่น 1.9.4 แยก
- MapLibre GL JS: "a TypeScript library that uses WebGL to render interactive maps from vector tiles in a browser." และ "MapLibre GL JS v6 ships as ES modules only (`maplibre-gl.mjs`)." [M7] ตัวอย่าง [M8] ใช้แผ่นภาพ raster ของ OpenStreetMap เป็นแผนที่ฐาน จึงแสดงแผ่นภาพ raster ได้ด้วย ไม่ได้อ่านเอกสารเรื่องท่าทางสัมผัสของ MapLibre
- ไม่ได้ทดสอบไลบรารีใดบนโทรศัพท์จริง

## 3. คำถามที่ 2: ผู้ให้บริการแผนที่ฐานและภาพถ่าย

### 3.1 สิ่งที่บุคคลที่สามได้รับเมื่อแสดงแผนที่

ข้อนี้รวมข้อความจากเอกสารกับข้อสังเกตจากรูปแบบของคำขอ ซึ่งระบุแยกกัน

- **ข้อสังเกตจากรูปแบบคำขอ (ไม่ใช่ข้อความจากเอกสาร)** แผนที่แบบแผ่นภาพให้เบราว์เซอร์ของผู้ใช้ขอแผ่นภาพจากเซิร์ฟเวอร์ของผู้ให้บริการโดยตรง ที่อยู่ของแผ่นภาพมีระดับซูมและเลขแผ่น เช่น `https://tile.openstreetmap.org/{z}/{x}/{y}.png` [M13] ผู้ให้บริการจึงเห็นว่าที่อยู่ IP ใดดูพื้นที่ใด เมื่อใด หมุดและวงกลมที่หน้าเว็บวาดจากข้อมูลของเราไม่อยู่ในคำขอแผ่นภาพ ที่ละติจูด 18.5 องศา แผ่นภาพหนึ่งแผ่นที่ซูม 18 กว้างราว 145 เมตร (คำนวณเอง: 40,075,017 × cos 18.5° ÷ 2^18) แผนที่ที่เปิดโดยมีบ้านผู้ป่วยอยู่กลางจอจึงบอกตำแหน่งได้ในระดับกลุ่มบ้าน
- **OpenStreetMap Foundation** นโยบายความเป็นส่วนตัวระบุว่าเก็บที่อยู่ IP ชนิดของเบราว์เซอร์และอุปกรณ์ ระบบปฏิบัติการ หน้าที่อ้างอิงมา วันเวลา และหน้าที่เข้าถึง และ "Map tiles are provided by a global network of cache servers." ข้อมูลส่วนบุคคล "other than any associated with a tile request" เก็บในสหราชอาณาจักรและเนเธอร์แลนด์ ที่เก็บของข้อมูลคำขอแผ่นภาพไม่ได้ระบุ [M14]
- **Google** ข้อ 4.4(a): "To provide the Services through the Customer Application(s), Google collects and receives data from Customer and End Users (and End Users’ End Users, if any), including search terms, IP addresses, and latitude/longitude coordinates. Customer acknowledges and agrees that Google and its Affiliates may use and retain this data to provide and improve Google products and services, subject to the Google Privacy Policy" และข้อ 4.4(c)(ii): "Customer will not provide to Google (1) any End User’s personally identifiable information" [M26]
- **Cloudflare Pages** ใส่ `Referrer-Policy: strict-origin-when-cross-origin` ให้ทุกคำตอบโดยค่าเริ่มต้น [M57] นโยบายของ OpenStreetMap กำหนดว่า "Browsers are expected to send a valid Referer header." และ "Do not set a restrictive Referrer-Policy that prevents the Referer header being sent" [M13] ไม่ได้อ่านเอกสารที่นิยามว่าค่านี้ส่งส่วนใดของที่อยู่หน้าเว็บ
- ไม่ได้อ่านนโยบายความเป็นส่วนตัวของ Esri, Longdo, GISTDA, MapTiler, Stadia Maps, Mapbox และ Cloudflare R2

### 3.2 OpenStreetMap: เซิร์ฟเวอร์แผ่นภาพมาตรฐาน [M13]

นโยบายไม่กำหนดให้มี key หรือบัญชี และไม่มีค่าใช้จ่าย แผ่นภาพเป็นแผนที่ที่วาดจากข้อมูลของ OpenStreetMap (ไฟล์ PNG) ไม่ใช่ภาพถ่าย

- เงื่อนไขทั่วไป: "Our tile servers are not: they are funded by donations and sponsorship, and capacity is limited." "Availability is best-effort: there is no SLA or guarantee." และ "We may block access, without notice, if your usage degrades the service."
- ที่อยู่: "Use exactly: https://tile.openstreetmap.org/{z}/{x}/{y}.png"
- การแสดงที่มา: "Show OpenStreetMap licence attribution clearly on the map (typically bottom-right)." และ "Do not hide attribution beneath UI, behind toggles, or off-screen."
- แคช: "Do not bypass caches." และ "If your cache cannot read them, cache each tile for at least 7 days."
- การดาวน์โหลดล่วงหน้า: "Bulk downloading is any pre-emptive fetching of tiles other than those a user is actively viewing." และ "Offline use is not permitted on tile.openstreetmap.org."
- ข้อมูลส่วนบุคคล: "Use of OSMF services is subject to the OSMF Privacy Policy. Do not submit personal or confidential data to our services."
- หน้าไม่มีตัวเลขเพดานจำนวนคำขอ และไม่มีข้อความแยกการใช้ของหน่วยงานรัฐ
- ข้อมูลของ OpenStreetMap ในอำเภอสอง ณ วันที่ค้น [M45]: อาคาร 37 หลัง (`way` ที่มี `building`) ถนนและทาง 2,658 เส้น (`way` ที่มี `highway`) และจุดที่มีบ้านเลขที่ (`addr:housenumber`) 4 จุด

### 3.3 Esri World Imagery (ภาพถ่ายดาวเทียม)

- **เนื้อหา** "This layer presents low-resolution satellite imagery for the world and high-resolution satellite and aerial imagery, typically within 3-5 years of currency, for most of the world." ที่มาที่ต้องแสดง: "Esri, Vantor, Earthstar Geographics, and the GIS User Community" [M17] บริการให้แผ่นภาพ JPEG ขนาด 256 พิกเซล และ `exportTilesAllowed` เป็น `false` [M19]
- **ภาพในอำเภอสอง** ผลของคำสั่ง `identify` ที่สามจุด [M19]: จุด 18.4802, 100.1643 และจุด 18.3464, 100.1763 เป็นภาพของ Vantor ("Vivid") ถ่าย 3 มีนาคม 2026 ความละเอียด 0.34 เมตร ความถูกต้องเชิงตำแหน่ง ("ACCURACY (M)") 5 เมตร จุด 18.60, 100.19 เป็นภาพถ่าย 2 มีนาคม 2019 ความละเอียด 0.46 เมตร ความถูกต้อง 5 เมตร ทั้งสามจุดมีภาพถึงระดับ 18 ตรวจเพียงสามจุด ไม่ได้ดูภาพจริง
- **ข้อตกลง** รายการระบุว่า "This work is licensed under the Esri Master License Agreement." และ "This layer is not intended to be used to export tiles for offline." [M17] สรุปข้อตกลงหนึ่งหน้า [M18] เขียนว่า ผู้ที่มี ArcGIS Online subscription "Use items owned by Esri in ArcGIS Online in conjunction with Esri software or an ArcGIS Online subscription for projects and applications that are for internal or external use." ภายใต้เงื่อนไข "Provide attribution to Esri and its data providers." และ "Use with Esri software and comply with its terms of use. If you do not have Esri software, you must purchase an ArcGIS Online subscription." ห้าม "Systematically harvest basemap tiles", "Redistribute basemap tiles" และ "Download, redistribute or self-host any content hosted by Esri." ผู้ที่ใช้ ArcGIS Location Platform ให้ "Refer to the ArcGIS Location Platform FAQ" ซึ่งอ่านไม่ได้ (หน้าต้องใช้ JavaScript)
- **การวาดข้อมูลจากภาพ** รายการระบุว่า "This layer may be used in various ArcGIS apps to support data collection and editing, with the results used internally or shared with others, as described for these use cases" [M17] เอกสารที่ลิงก์ไป ("Esri World Imagery Uses Permitted") ไม่ได้อ่าน
- **ผ่าน ArcGIS Location Platform** บริการ Static Basemap Tiles: "You need ArcGIS Location Platform to use this service." ต้องมี access token ที่มีสิทธิ์ `premium:user:staticbasemaptiles` แผ่นภาพเป็น PNG 512 × 512 พิกเซล และ "All applications that use an ArcGIS API, SDK, service, content, or data must display Esri and data attribution." [M21] ราคา: "2M free then $0.15 per 1,000 tiles" และ basemap sessions "1K free then $4 per 1,000 sessions" [M20] หน้าราคาแสดง "Estimated monthly cost" ในส่วนคำนวณ แต่ข้อความที่อ่านไม่ได้เขียนตรง ๆ ว่าจำนวนฟรีนับรายเดือน และไม่ได้ระบุว่าการสมัครต้องใช้บัตรเครดิตหรือไม่
- เซิร์ฟเวอร์ `services.arcgisonline.com` ตอบคำขอข้อมูลของบริการโดยไม่มี key [M19] ข้อเท็จจริงนี้ไม่ได้แปลว่าข้อตกลงอนุญาตให้แอปที่ไม่มีบัญชี Esri ใช้แผ่นภาพ ข้อความที่กำหนดเงื่อนไขคือ [M18]

### 3.4 Google Maps Platform

- **บัญชีและ key** "To start using Google Maps Platform, you must create a billing-enabled Cloud project and enable the desired APIs or SDKs." และ "An API key is required to authenticate requests and track usage" [M24] "To use the Maps JavaScript API, you must enable billing on each of your projects and include an API key or OAuth token with all API or SDK requests" [M25]
- **ราคา ณ วันที่ค้น** [M22] ดอลลาร์สหรัฐต่อ 1,000 รายการที่คิดเงิน:

  | SKU | ฟรีต่อเดือน | ช่วงถัดไปถึง 100,000 |
  |---|---|---|
  | Dynamic Maps (การโหลดแผนที่ของ Maps JavaScript API) | 10,000 | $7.00 |
  | Static Maps | 10,000 | $2.00 |
  | Embed | Unlimited | ไม่คิด |
  | Geocoding | 10,000 | $5.00 |
  | Geolocation | 10,000 | $5.00 |
  | Map Tiles API: 2D Map Tiles | 100,000 | $0.60 (ถึง 1,000,000) |

  "map loads trigger the Dynamic Maps SKU" [M25] หน้าไม่ได้นิยามว่าการเลื่อน ซูม หรือสลับเป็นภาพดาวเทียมนับเพิ่มหรือไม่ "This free usage resets on the first day of each month, at midnight Pacific US time." และ "Free usage caps replace monthly $200 credit." (มีผล 1 มีนาคม 2025) [M23] ส่วนหน้า Get started ยังมีประโยคสรุปว่า "a $200 monthly credit for Google Maps Platform for eligible accounts" [M24] ซึ่งขัดกับ [M23] ไม่พบราคาเฉพาะของประเทศไทย
- **ข้อจำกัดเรื่องเนื้อหา** ข้อ 3.2.3 [M26]: "(a) No Scraping. Customer will not export, extract, or otherwise scrape Google Maps Content for use outside the Services." "(b) No Caching. Customer will not cache Google Maps Content except as expressly permitted under the Maps Service Specific Terms." "(c) No Creating Content From Google Maps Content. Customer will not create content based on Google Maps Content. For example, Customer will not: (i) trace or digitize roadways, building outlines, utility posts, or electrical lines from the Maps JavaScript API Satellite base map type" และ "(e) No Use With Non-Google Maps. ... Customer will not use the Google Maps Core Services with or near a non-Google Map in a Customer Application." นิยาม: "\"Google Maps Content\" means any content provided through the Services (whether created by Google or its third-party licensors), including map and terrain data, imagery, traffic data, and places data (including business listings)." ข้อตกลงไม่มีตัวอย่างที่กล่าวถึงพิกัดที่ผู้ใช้ปักหมุดเองบนแผนที่ของ Google ว่านับเป็น Google Maps Content หรือไม่
- **การเก็บพิกัดจากบริการของ Google** [M27]: Geocoding API ข้อ 6.2 "Customer must not use Google Maps Content from the Geocoding API in conjunction with a non-Google map." ข้อ 6.3.1 "Customer may temporarily cache latitude (lat) and longitude (lng) values from the Geocoding API for up to 30 consecutive calendar days, after which Customer must delete the cached latitude and longitude values." ข้อ 6.3.2 อนุญาตเก็บไม่จำกัดเวลา "solely to support the direct, End User facing functionality of the Customer Application that initiated the request ... Cached data must be logically isolated to the specific End User it is associated with and must not be used across multiple End Users." Geolocation API ข้อ 7.2 และ 7.3 มีข้อจำกัดแบบเดียวกัน (30 วัน และห้ามใช้กับแผนที่ที่ไม่ใช่ของ Google)
- **ข้อกำหนดต่อแอป** "Applications using the Maps JavaScript API must provide publicly accessible Terms of Use and a Privacy Policy that incorporates Google's Terms of Service and Privacy Policy, respectively." [M28] (หมายเหตุ: การอ่านหน้า [M28] ซ้ำเมื่อ 7 ธันวาคม 2569 ด้วยเครื่องมืออ่านเว็บไม่พบประโยคนี้ ข้อที่ยืนยันได้จากการอ่านซ้ำคือข้อ 3.2.2 (a) (i) ของ [M26] ซึ่งให้ข้อกำหนดการใช้ของแอปแจ้งผู้ใช้ว่ามีเนื้อหาของ Google Maps และอยู่ภายใต้ข้อกำหนดเพิ่มเติมของ Google Maps กับนโยบายความเป็นส่วนตัวของ Google ประโยคนี้จึงยังไม่ยืนยัน) และข้อ 3.2.1 ห้ามใช้ "to transmit, store, or process health information subject to United States HIPAA regulations" [M26] ซึ่งอ้างกฎหมายของสหรัฐ ไม่พบข้อความเรื่องข้อมูลสุขภาพภายใต้กฎหมายของประเทศอื่น
- มีภาพถ่ายดาวเทียม (ชนิดแผนที่ Satellite ที่ข้อ 3.2.3(c) กล่าวถึง) ไม่ได้ตรวจความละเอียดของภาพในอำเภอสอง

### 3.5 Longdo Map API (Metamedia Technology)

- **ราคา** แผน Free: "Map Transactions < 800,000 /เดือน" และ "Service Transactions < 100,000 /เดือน" พร้อม "Limit 60 Requests/นาที" และ "Limit 5,000 Requests/วัน" แผน Starter 8,250 บาทต่อเดือน (ต่ำกว่า 2,500,000 และ 300,000) แผน Basic 13,750 บาทต่อเดือน (ต่ำกว่า 5,000,000 และ 600,000) [M30] ไม่ได้อ่านนิยามของ transaction
- **บัญชีและ key** "In order to obtain the API, You must have a Longdo Map Account. After logging in the Longdo Map, supplying the URL of your service, and agreeing to the Terms of Service, You will be issued an alphanumeric key ... uniquely associated with your MM Account and the URL of your service." และ "You may not obtain more than one key for use in the Service." [M29]
- **เงื่อนไข** [M29]: ใช้ฟรีได้ "for your services that are accessible to consumers, freely or restricted, with or without charge" เมื่อเกินเพดาน บริการหยุดจนเดือนถัดไปหรือสมัครแผนเชิงพาณิชย์ ข้อ 1.5 "since this service is free of charge, MM reserves the right to include advertising at any time." ข้อ 1.6 "data retrieved via the APIs (such as geocodes or routing) must be used exclusively to obtain and display points or information on map images provided through the Service." ข้อ 2.3 ห้ามลบหรือบังเครื่องหมายและลิงก์บนภาพแผนที่ ข้อ 5.1 ผู้ให้บริการระงับหรือเลิกบริการได้ทุกเมื่อ
- **ภาพถ่ายดาวเทียม** รายการชั้นแผนที่ของ API v3 มี `THAICHOTE` ("Thaichote satellite base layer"), `SPHERE_IMAGES` ("sphere satellite/aerial base layer"), `SPHERE_HYBRID`, `GOOGLE_SATELLITE` และ `GOOGLE_HYBRID` [M31] ไม่ได้อ่านเงื่อนไขของชั้นที่มาจากผู้ให้บริการอื่น และไม่ได้ตรวจความละเอียดของภาพในอำเภอสอง

### 3.6 GISTDA Sphere

- ข้อตกลงของ API [M33]: "The API can be used, unless agreed otherwise with GISTDA, with a fee based on the pre-paid credit scheme. You must pre-purchase or obtain pre-paid credits in your sphere account" และ "In order to obtain the API key(s), You must have a sphere Map Account." ข้อ 2.3 ห้ามลบหรือบังเครื่องหมายและลิงก์บนภาพแผนที่
- ข้อตกลงของบริการ Sphere ทั่วไป [M32]: "For individual users, GISTDA sphere ... is made available for your personal and non-commercial use only. For business users, GISTDA sphere is made available for your internal use only and may not be commercially redistributed" และ "You may not use GISTDA sphere in a manner which gives you or any other person access to mass downloads or bulk feeds of map imagery, search results, and numerical latitude and longitude coordinates." และ "The imagery is copyrighted and may not be copied, even if modified or merged with other data or software." ข้อตกลงไม่มีข้อความแยกสำหรับหน่วยงานรัฐ
- **ยังไม่ได้อ่าน** ราคาต่อเครดิต จำนวนเครดิตฟรี และรายการชั้นภาพถ่าย หน้าแรกและหน้าเอกสารของ `sphere.gistda.or.th` สร้างเนื้อหาด้วย JavaScript การดาวน์โหลดได้หน้าเปล่า ต้องเปิดด้วยเบราว์เซอร์จึงจะอ่านได้

### 3.7 NOSTRA Map

**ยังไม่ได้อ่าน** หน้า `https://developer.nostramap.com/developer/V1/pricingPlans.html` ตอบ HTTP 503 ทั้งสองครั้งที่ลอง ไม่ได้อ่านข้อตกลงที่ `https://www.nostramap.com/en-terms-nostra/`

### 3.8 MapTiler, Stadia Maps และ Mapbox

| ผู้ให้บริการ | ระดับฟรี | เงื่อนไขที่หน้าราคาระบุ | แผนเสียเงินถูกที่สุด | ภาพถ่ายดาวเทียมในระดับฟรี |
|---|---|---|---|---|
| MapTiler [M34] | $0 ต่อเดือน: 5,000 sessions และ 100,000 API requests | "Suitable for testing, PoC, prototyping, personal, or non-commercial use." มี "MapTiler logo on the map" "No credit card needed" และ "On a FREE plan service will pause until the next month without an upgrade to paid plans." ต้องมีบัญชีและ key | Flex "$30/month (USD)": 25,000 sessions และ 500,000 requests | ไม่พบข้อความ |
| Stadia Maps [M35] | "$0/month": 200,000 credits | "Commercial use not allowed." และ "Standard basemaps" หน้าไม่ระบุว่าการใช้ของหน่วยงานรัฐนับเป็นเชิงพาณิชย์หรือไม่ เว็บยืนยันตัวด้วยโดเมนที่ลงทะเบียน: "validating the `Origin` and `Referer` headers that browsers automatically send with every request." | Starter "$20/month": 1,000,000 credits | ไม่มี ตามหน้าราคา ภาพถ่ายดาวเทียมเริ่มที่แผน Standard |
| Mapbox [M36] | Map Loads for Web "Up to 50,000" ต่อเดือน Raster Tiles API "Up to 750,000" Static Tiles API "Up to 200,000" | "A map load is counted every time Mapbox GL JS initializes on a webpage or in a web app." ไม่ได้อ่านข้อตกลงการใช้และข้อกำหนดเรื่องบัตรเครดิต | ช่วง 50,001 ถึง 100,000 map load "$5.00" ต่อ 1,000 | Raster Tiles API ให้ "raster tiles generated from satellite imagery tilesets" |

ทั้งสามรายไม่ได้อ่านข้อตกลงการใช้ฉบับเต็ม อ่านเฉพาะหน้าราคา

### 3.9 เก็บ vector tile เองด้วย Protomaps PMTiles

- **ข้อมูล** Protomaps Basemap เป็น "a general purpose vector base map" ที่ได้จาก OpenStreetMap "A full planet file is roughly 120 gigabytes, including zoom levels from 0 to 15." และ "distributed as an Open Database License Produced Work (OpenStreetMap attribution required)." [M37] รายการ build ณ วันที่ค้น: ไฟล์ล่าสุด `20261206.pmtiles` ขนาด 140,201,229,764 ไบต์ [M38] เป็นแผนที่ถนน ไม่มีภาพถ่าย และในอำเภอสองมีอาคารเพียง 37 หลัง (ข้อ 3.2)
- **การตัดเฉพาะพื้นที่** `pmtiles extract INPUT.pmtiles OUTPUT.pmtiles --bbox=MIN_LON,MIN_LAT,MAX_LON,MAX_LAT` และตัวเลือก `--maxzoom` [M37] เอกสารไม่ให้ตัวอย่างขนาดของพื้นที่เล็ก
- **ขนาดของพื้นที่ที่สนใจ (คำนวณเอง)** อ่านส่วนหัวและสารบัญของ `20261206.pmtiles` ด้วย HTTP Range แล้วรวมขนาดของแผ่นข้อมูลที่ไม่ซ้ำกันทุกระดับ 0 ถึง 15 ที่ทับกรอบสี่เหลี่ยม ไม่ได้รันคำสั่ง `pmtiles extract` ไฟล์จริงจะใหญ่กว่าเล็กน้อยเพราะมีสารบัญและ metadata

  | กรอบ | แผ่นข้อมูลที่ซูม 15 | ขนาดรวมซูม 0 ถึง 15 | ซูม 0 ถึง 14 |
  |---|---|---|---|
  | กรอบของอำเภอสองตามขอบเขตใน OpenStreetMap (ละติจูด 18.2891 ถึง 18.8355 ลองจิจูด 99.9996 ถึง 100.4231) | 2,106 | 3,669,016 ไบต์ (3.50 MiB) | 2,593,661 ไบต์ |
  | กรอบที่คลุมจังหวัดแพร่โดยประมาณ (ละติจูด 17.65 ถึง 18.85 ลองจิจูด 99.35 ถึง 100.60 กำหนดเอง) | 13,224 | 19,540,473 ไบต์ (18.64 MiB) | 11,729,111 ไบต์ |

- **การวาง** ตัวอ่านใช้กับ MapLibre ด้วย `maplibregl.addProtocol("pmtiles",protocol.tile);` และที่อยู่รูป `pmtiles://https://example.com/example.pmtiles` [M37] ที่เก็บต้อง "supports HTTP Range Requests" และ "Proper support for Cross-Origin Resource Sharing is required if your map frontend is hosted on a different domain." [M37]
- **Cloudflare Pages** "The maximum file size for a single Cloudflare Pages site asset is 25 MiB." และ Free plan มีได้ "up to 20,000 files" [M55] แต่ "Pages returns `200` responses for HTTP range requests." [M57] ซอร์สของ `pmtiles` 4.5.0 โยนข้อผิดพลาดเมื่อได้สถานะ 200 ที่ไม่มี `Content-Length` หรือมีค่าเกินช่วงที่ขอ: "Server returned no content-length header or content-length exceeding request. Check that your storage backend supports HTTP Byte Serving." [M39] ไม่ได้ทดสอบจริงบน Pages
- **Cloudflare R2** ระดับฟรีต่อเดือน: "10 GB-month / month", Class A "1 million requests / month", Class B "10 million requests / month" และ "There are no charges for egress bandwidth for any storage class." [M58] เอกสารของ Protomaps: R2 "does not have bandwidth fees, only per-request fees." และเตือนว่า "Cloudflare R2 is known to have higher latency (500ms or higher) than other Cloud Storage products" ทางเลือกที่ใช้ Worker เป็นตัวส่งแผ่นข้อมูลมีค่า Workers "$5 USD per month" ตามเอกสารนั้น [M37] ไม่พบว่าการเปิดใช้ R2 ต้องผูกวิธีชำระเงินหรือไม่
- ไม่ได้ค้นแหล่งภาพถ่ายดาวเทียมที่นำมาเก็บเองได้

## 4. คำถามที่ 3: พิกัดและขอบเขตของหมู่บ้าน

### 4.1 กรมการปกครอง: "ข้อมูลที่ตั้งและสภาพทั่วไปของหมู่บ้านใน 76 จังหวัด" [M41]

- **ระเบียนของชุดข้อมูล** ชื่อชุด `gis-01` หน่วยงาน กรมการปกครอง ผู้ดูแล "ศูนย์สารสนเทศเพื่อการบริหารงานปกครอง" คำอธิบายมีเพียงคำสำคัญ "GIS, LAT, LONG, เขตพื้นที่, เขตพื้นที่การปกครอง, หมู่บ้าน, ตำบล, อำเภอ, จังหวัด" หมวด "ข้อมูลสาธารณะ" ชนิด "ข้อมูลภูมิสารสนเทศเชิงพื้นที่" วันเผยแพร่ 5 กันยายน 2023 ความถี่การปรับปรุง "ไม่มีการปรับปรุงหลังจากการจัดเก็บข้อมูล" มี 78 ไฟล์ (รายจังหวัดและพจนานุกรมข้อมูล)
- **ไฟล์ของจังหวัดแพร่** JSON เป็นรายการ 726 แถว แยกตามอำเภอ: เมืองแพร่ 184 สูงเม่น 110 ร้องกวาง 93 ลอง 90 สอง 85 วังชิ้น 77 เด่นชัย 52 หนองม่วงไข่ 35 ช่องที่ใช้เชื่อม: `pcode`, `acode`, `tcode` (8 หลัก), `mcode` (8 หลัก), `pname`, `aname`, `tname`, `mname` ช่องพิกัด: `oct_side15_lat`, `oct_side15_lon` ช่องอื่นมีจำนวนประชากร จำนวนบ้าน ระยะทาง ถนน แหล่งน้ำ และสภาพภูมิประเทศ แถวตัวอย่าง: `mcode` `54060101` ตำบลบ้านหนุน หมู่บ้าน "หนุนเหนือ" ละติจูด `18.48024248700307` ลองจิจูด `100.16430750489235`
- **อำเภอสอง (ตรวจด้วยสคริปต์)** 85 แถว รหัสอำเภอ `5406` แยกตามตำบล: ห้วยหม้าย 17 หัวเมือง 13 บ้านกลาง 12 เตาปูน 12 บ้านหนุน 11 สะเอียบ 10 ทุ่งน้าว 6 แดนชุมพล 4 ทุกแถวมี `mcode` 8 หลักไม่ซ้ำกัน ซึ่งสองหลักท้ายเป็น 01 ถึง 17 และทุกแถวมีพิกัดเป็นตัวเลข 84 แถวอยู่ในกรอบของอำเภอตามขอบเขตใน OpenStreetMap หนึ่งแถวอยู่นอกกรอบ: `54060505` "แม่ทะ" ตำบลหัวเมือง ที่ 18.2044, 100.1941 (ขอบล่างของกรอบคือ 18.2891) ระยะจากจุดหนึ่งถึงจุดที่ใกล้ที่สุด: ต่ำสุด 31 เมตร มัธยฐาน 480 เมตร สูงสุด 20,065 เมตร และ 4 จุดมีจุดอื่นอยู่ใกล้กว่า 50 เมตร
- **สิ่งที่ไม่ทราบ** ไฟล์ `data_dictionary.json` มีชื่อช่อง 91 ช่อง แต่คำอธิบายของทุกช่องว่างเปล่า ฉบับ XLS ไม่มีที่อยู่ให้ดาวน์โหลด จึงไม่ทราบว่าพิกัดหมายถึงจุดใด (ที่ทำการผู้ใหญ่บ้าน ศูนย์กลางหมู่บ้าน หรืออย่างอื่น) ใครเป็นผู้บันทึก บันทึกเมื่อใด และใช้ datum ใด ไม่ได้เทียบจำนวน 85 แถวและรหัสกับไฟล์สถิติของกรมการปกครองที่ระบบใช้นำเข้า `villages`
- **เทียบกับ OpenStreetMap** จุดหมู่บ้านใน OpenStreetMap ที่ชื่อตรงกับ `mname` (ตัดคำว่า "บ้าน") มี 25 คู่ ในจำนวนนี้ 22 คู่ห่างกัน 63 ถึง 1,189 เมตร คู่ที่ห่างมาก: "แม่ทะ" 14,710 เมตร (แถวเดียวกับที่อยู่นอกกรอบ) "กลาง" 5,697 เมตร และ "ดอนแก้ว" ของตำบลสะเอียบ 36,472 เมตร ซึ่งเป็นหมู่บ้านชื่อซ้ำในอีกตำบลหนึ่ง หลายชื่อมีมากกว่าหนึ่งหมู่ (เช่น ลองลือบุญ หมู่ 3, 6 และ 8) การจับคู่ด้วยชื่อจึงไม่ชี้หมู่เดียว
- **สัญญาอนุญาต** ระเบียนระบุ `license_id` ว่า "Open Data Common" ไม่มี URL ค่านี้ไม่อยู่ในรายการสัญญาอนุญาตมาตรฐานของ data.go.th ซึ่งมี "Open Data Commons Public Domain Dedication and License (PDDL)", "Open Data Commons Open Database License (ODbL)" และ "Open Data Commons Attribution License" แยกกัน [M40] จึงไม่ทราบว่าหมายถึงฉบับใด ข้อกำหนดกลางของ data.go.th คือ DGA Open Government License [M43]: "The User can copy, publish, distribute or benefitially processing the Data in whatever methods" และ "The User shall state references for the Use of Data, at all the time, which are referred to the souces of Data and organizations or individuals whom such Data owned by." และ "In case of no reference specified, the Data without the reference deem to be contrary to this Terms." ไม่พบข้อความที่บอกว่าข้อกำหนดกลางนี้ใช้กับชุดข้อมูลที่ระบุสัญญาอนุญาตของตนเองหรือไม่

### 4.2 OpenStreetMap ในอำเภอสอง [M45]

คำสั่งที่ใช้กับ `https://overpass-api.de/api/interpreter`:

1. หา relation ของอำเภอ: `[out:json][timeout:60];rel["boundary"="administrative"]["name"~"สอง"]["admin_level"~"^(4|5|6)$"];out tags;` ได้ relation `18965239` ชื่อ "อำเภอสอง" `admin_level` 6
2. นับสถานที่: `[out:json][timeout:120];rel(18965239);map_to_area->.a;(node["place"](area.a);way["place"](area.a);rel["place"](area.a););out tags center;`
3. ขอบเขตการปกครองที่อยู่ข้างใน: `[out:json][timeout:120];rel(18965239);out tags bb;rel(18965239);map_to_area->.a;rel["boundary"="administrative"](area.a);out tags;`
4. นับอาคาร ถนน และบ้านเลขที่: `...;(way["building"](area.a);rel["building"](area.a););out count;way["highway"](area.a);out count;node["addr:housenumber"](area.a);out count;way["addr:housenumber"](area.a);out count;`

ผล: วัตถุที่มี `place` 42 รายการ คือ `node` `village` 26, `node` `hamlet` 5, `way` `village` 4, `node` `municipality` 6 และ `node` `town` 1 รวมหมู่บ้านและกลุ่มบ้าน 35 รายการ เทียบกับ 85 หมู่บ้านใน [M41] ในจำนวน 35 รายการนี้ 23 รายการมีแท็ก `name` 7 รายการมีเฉพาะชื่อภาษาอังกฤษ และ 5 รายการไม่มีชื่อ ไม่มีรายการใดมีแท็กรหัสหมู่บ้าน แท็ก `source` ที่พบคือ `geonames` (9), `Sign` หรือ `sign` (5) และ `bing` (4) อีก 17 รายการไม่ระบุที่มา คำสั่งที่ 3 คืนเฉพาะ relation ของอำเภอเอง ไม่มีขอบเขตตำบลหรือหมู่บ้านใน OpenStreetMap ภายในอำเภอนี้

**สัญญาอนุญาต** "OpenStreetMap is open data, licensed under the Open Data Commons Open Database License (ODbL)" และ "If you alter or build upon our data, you may distribute the result only under the same license." [M15] คำถามที่พบบ่อยของมูลนิธิ: "If you do not make Public Use of the data, then you do not have to share anything with anybody." และ "Where you make our data or any Derivative Database available to others, it must continue to be licensed under the ODbL." และ "at a high level, a Derivative Database is created where you adapt, modify, enhance, correct or extend our data." [M16] คำถามที่พบบ่อยระบุว่าไม่ใช่คำแนะนำทางกฎหมาย ไม่ได้อ่านข้อความของ ODbL ฉบับเต็มและ Attribution Guideline

### 4.3 ขอบเขตตำบล และพิกัดระดับตำบล

- **HDX COD-AB** "Thailand administrative level 0-3 boundaries (COD-AB) dataset" มี "Admin 1: 77 Province", "Admin 2: 928 District", "Admin 3: 7425 Sub-district (Tambon)" ที่มา "Royal Thai Survey Department" วิธีได้มา "Acquired by ICRC from the Royal Thai Survey Department ... and made available to OCHA." สัญญาอนุญาต "Creative Commons Attribution for Intergovernmental Organisations (CC BY-IGO)" ขอบเขต "created by the source" เมื่อ 1 มกราคม 2022 ไฟล์ GeoJSON บีบอัดของทั้งประเทศ 436,725,731 ไบต์ [M44] ไม่มีระดับหมู่บ้าน ไม่ได้ดาวน์โหลดไฟล์ จึงไม่ได้ตรวจว่ารหัสตำบลในไฟล์ตรงกับรหัสของกรมการปกครองหรือไม่
- **กรมการปกครอง "ข้อมูลพิกัด LAT/LONG ที่ตั้งตำบล"** คำอธิบาย: "ข้อมูลพิกัด LAT/LONG ที่บ่งชี้ชื่อตำบล อำเภอ จังหวัด (ในรูปแบบ Microsoft Excel) ซึ่งได้จัดทำจากข้อมูลขอบเขตการปกครองของกรมการปกครอง" สัญญาอนุญาต "Creative Commons Attributions" ไฟล์ `tambon.xlsx` แก้ไขล่าสุด 22 เมษายน 2020 [M42] ไม่ได้เปิดไฟล์

### 4.4 แหล่งอื่นที่ค้นแล้วไม่พบ

- ค้น data.go.th [M40] ด้วยคำ "พิกัดหมู่บ้าน", "ตำแหน่งหมู่บ้าน", "ขอบเขตหมู่บ้าน", "ที่ตั้งหมู่บ้าน", "ขอบเขตตำบล", "ขอบเขตการปกครอง", "แนวเขตการปกครอง", "LAT/LONG", "รหัสหมู่บ้าน", "กรมการพัฒนาชุมชน หมู่บ้าน พิกัด", "จปฐ หมู่บ้าน" และ "GISTDA ขอบเขต" พบชุดของบางจังหวัดและบางท้องถิ่น (เช่น ลำปาง ศรีสะเกษ กำแพงเพชร อุตรดิตถ์) ไม่พบชุดของจังหวัดแพร่นอกจาก [M41] และ**ไม่พบขอบเขตหมู่บ้านแบบรูปหลายเหลี่ยมระดับประเทศ**
- ค้น `catalog.dopa.go.th` ด้วยคำ "ขอบเขต", "พิกัด" และ "แนวเขต" ได้ 0 รายการ
- ไม่พบชุดพิกัดหมู่บ้านของกรมการพัฒนาชุมชน สำนักงานสถิติแห่งชาติ และ GISTDA จากการค้นข้างต้น ไม่ได้ค้นเว็บไซต์ของแต่ละหน่วยงานโดยตรง จึงยืนยันไม่ได้ว่าไม่มี
- ไม่ได้ค้นว่ากฎหมายหรือระเบียบกำหนดให้หมู่บ้านมีแนวเขตที่สำรวจแล้วหรือไม่
- ค้นโครงสร้างมาตรฐานข้อมูล 43 แฟ้มของกระทรวงสาธารณสุข (แฟ้ม HOME และ VILLAGE) เพื่อดูว่าระบบของหน่วยบริการเก็บพิกัดบ้านอยู่แล้วหรือไม่ ไม่พบเอกสารโครงสร้างฉบับทางการจากการค้นหนึ่งครั้ง **ยังไม่ได้อ่าน**

## 5. คำถามที่ 4: การเก็บตำแหน่งของบ้าน

### 5.1 Geolocation API ของเบราว์เซอร์

- **เงื่อนไข** "This feature is available only in secure contexts (HTTPS), in some or all supporting browsers." และ "users must grant explicit permission via a prompt when either `Geolocation.getCurrentPosition()` or `Geolocation.watchPosition()` is called (unless the permission state is already `granted` or `denied`)." ค่าเริ่มต้นของ Permissions Policy `geolocation` คือ `self` [M46] ข้อกำหนดของ W3C: "requires express permission from an end-user before any location data is shared." [M47]
- **แหล่งของตำแหน่ง** "The browser will use the best available functionality on the device to access this information (for example, GPS)." [M46] ตัวเลือก `enableHighAccuracy` "provides a hint that the application would like to receive the most accurate location data." [M47]
- **ค่า `accuracy`** "a strictly positive `double` representing the accuracy, with a 68% confidence level, of the `GeolocationCoordinates.latitude` and `GeolocationCoordinates.longitude` properties expressed in meters." [M46] ข้อกำหนดของ W3C: "denotes the position accuracy radius in meters." ที่ "the 68% confidence level in meters (1 standard deviation)" และ "The geographic position information is provided in terms of World Geodetic System coordinates." [M47] เอกสารของ Android อธิบายค่าเดียวกันของระบบว่า "there is a 68% chance that the true location of the device is within a distance of this uncertainty of the reported location." [M48] ตำแหน่งจริงจึงอยู่นอกวงที่รายงานได้ราวหนึ่งในสามของครั้ง
- **ข้อพึงปฏิบัติของผู้รับตำแหน่ง** "Recipients ought to dispose of location information once that task is completed." และ "ought to clearly and conspicuously disclose the fact that they are collecting location data." [M47]
- **ความแม่นยำจริงบนโทรศัพท์** "GPS-enabled smartphones are typically accurate to within a 4.9 m (16 ft.) radius under open sky (view source at ION.org). However, their accuracy worsens near buildings, bridges, and trees." [M49] หน้า Google Maps Help ที่อ่านไม่มีตัวเลขความแม่นยำของ GPS, Wi-Fi หรือเสาสัญญาณ มีเพียง "You could be anywhere within the light blue circle." [M54] **ไม่พบ**ตัวเลขจากแหล่งทางการสำหรับสภาพในอาคาร ใต้ต้นไม้ หรือเมื่อเบราว์เซอร์ใช้ Wi-Fi หรือเสาสัญญาณแทน GPS

### 5.2 การปักหมุดบนแผนที่

- ทำได้ทั้งใน Leaflet และ MapLibre (แพ็กเกจ react-leaflet มี `Marker` และ `@vis.gl/react-maplibre` มี `marker`) [M3] ไม่ได้อ่านเอกสารเรื่องหมุดที่ลากได้
- ความแม่นยำของหมุดขึ้นกับสิ่งที่เห็นบนแผนที่ฐาน: แผนที่ถนนของ OpenStreetMap ในอำเภอสองมีอาคาร 37 หลัง (ข้อ 3.2) ภาพของ Esri ในอำเภอสองมีความละเอียด 0.34 ถึง 0.46 เมตร และความถูกต้องเชิงตำแหน่งที่ผู้ให้บริการระบุคือ 5 เมตร ที่จุดที่ตรวจ [M19]
- ข้อจำกัดของแต่ละผู้ให้บริการต่อการสร้างข้อมูลจากภาพ: Google ห้าม "trace or digitize ... building outlines" จากภาพดาวเทียม [M26] และเอกสารนโยบายสรุปว่า "don't trace or digitize features from satellite imagery" [M28] Esri ระบุว่าชั้นภาพใช้ "to support data collection and editing" ได้ตามกรณีที่เอกสารอีกฉบับกำหนด ซึ่งไม่ได้อ่าน [M17] GISTDA Sphere ห้ามใช้ในทางที่ให้ "mass downloads or bulk feeds of ... numerical latitude and longitude coordinates" [M32] ไม่มีเอกสารใดกล่าวตรง ๆ ถึงการปักหมุดหนึ่งจุดต่อบ้านหนึ่งหลังโดยเจ้าหน้าที่

### 5.3 การแปลงค่าที่ผู้ใช้วาง

- **"lat,lng" ธรรมดา** แปลงในเบราว์เซอร์ได้โดยไม่เรียกบริการใด พิกัดของอำเภอสองอยู่ในช่วงละติจูด 18.29 ถึง 18.84 และลองจิจูด 100.00 ถึง 100.42 [M45] ซึ่งสองค่าไม่ทับกัน จึงตรวจการสลับลำดับได้
- **Plus Codes** "A location can be converted back to a location completely offline, without any data tables to lookup or online services required." รหัส 10 หลักคือ "a 14 by 14 meter wide area" และขั้นถัดไป "approximately 3.5x2.8 meters" รหัสแบบสั้น: "Recovering shortened codes works by providing the short code and a reference location." และถ้าตำแหน่งอ้างอิงเป็นชื่อสถานที่ "use of a geocoding service might be necessary to recover the original location." [M53] รหัสเต็มจึงแปลงในเบราว์เซอร์ได้ รหัสสั้นที่มีชื่อเมืองต่อท้ายต้องมีตำแหน่งอ้างอิง แพ็กเกจ npm `open-location-code` รุ่นล่าสุดคือ 1.0.3 เผยแพร่ปี 2015 สัญญาอนุญาต Apache-2.0 [M1] ไม่ได้ตรวจว่ามีแพ็กเกจที่ใหม่กว่า
- **ลิงก์ของ Google Maps** เอกสาร Maps URLs [M50] นิยามเฉพาะลิงก์ที่มี `api=1` เช่น `https://www.google.com/maps/search/?api=1&query=47.5951518%2C-122.3316393` ซึ่งอ่านพิกัดจากพารามิเตอร์ `query` ได้ในเบราว์เซอร์ **ไม่พบ**เอกสารทางการของรูปแบบลิงก์ที่ปุ่มแชร์ของแอปสร้าง (ทั้งลิงก์ยาวและลิงก์สั้น) รูปแบบเหล่านั้นจึงไม่มีข้อผูกพันว่าจะคงเดิม
- **ลิงก์สั้น** ลิงก์สั้นไม่มีพิกัดอยู่ในตัว ต้องตามการเปลี่ยนเส้นทางไปยังเซิร์ฟเวอร์ของ Google จึงจะได้ที่อยู่เต็ม **ยังไม่ได้ทดสอบ**ว่าเบราว์เซอร์ตามการเปลี่ยนเส้นทางนั้นจากหน้าเว็บของเราได้หรือไม่ และไม่ได้อ่านเอกสารว่า Google อนุญาตให้โปรแกรมทำเช่นนั้นหรือไม่ ถ้าทำที่ server Apps Script มี URL Fetch ตามที่ [`ai-report-drafting-facts.md`](ai-report-drafting-facts.md) ข้อ 4.1 บันทึกไว้ และคำขอนั้นส่งลิงก์ของผู้ใช้ให้ Google
- **ชื่อสถานที่หรือที่อยู่** ต้องใช้บริการ geocoding ของบุคคลที่สาม ข้อจำกัดของ Google อยู่ในข้อ 3.4 ไม่ได้ค้นบริการ geocoding อื่น

## 6. คำถามที่ 5: ทางเลือกที่ไม่ฝังแผนที่

- **Google Maps URLs** "You don't need a Google API key to use Maps URLs." และ "The parameter `api=1` identifies the version of Maps URLs this URL is intended for. This parameter is required in every request." [M50] การกระทำที่มี: search, directions, display a map, create a shortlist และ display a Street View panorama
  - ค้นหาด้วยพิกัด: `https://www.google.com/maps/search/?api=1&query=<lat>%2C<lng>` ผลคือ "there is a pin in the map, but no additional place information is provided"
  - นำทาง: `https://www.google.com/maps/dir/?api=1&destination=<lat>%2C<lng>` มี `travelmode` (`driving`, `walking`, `bicycling`, `two-wheeler`, `transit`) และ `dir_action=navigate`
  - แสดงแผนที่: `https://www.google.com/maps/@?api=1&map_action=map&center=<lat>%2C<lng>&zoom=<0–21>&basemap=satellite` ค่า `basemap` คือ "roadmap (default), satellite, or terrain" การกระทำนี้ "returns a map with no markers or directions"
  - "URLs are limited to 2,048 characters for each request."
  - **วาดรัศมีไม่ได้** ค้นทั้งหน้าไม่พบคำว่า circle, radius, polygon, overlay หรือ shape [M50]
  - เมื่อผู้ใช้เปิดลิงก์ พิกัดในลิงก์ถูกส่งถึง Google จากอุปกรณ์และบัญชีของผู้ใช้เอง (ข้อสังเกตจากรูปแบบลิงก์)
- **Apple Maps** ลิงก์รูป `https://maps.apple.com/place?coordinate=<lat>,<lng>&name=<ชื่อ>` และ `https://maps.apple.com/directions?destination=...` พารามิเตอร์ `map` รับ "`explore`, `driving`, `transit`, `satellite`, or `hybrid`" หน้าไม่กล่าวถึง key และไม่มีพารามิเตอร์สำหรับวงกลม รัศมี หรือชั้นซ้อน [M51]
- **Google Maps Embed API** "All Maps Embed API requests are available at no charge with unlimited usage." ตัวอย่างเป็น `<iframe>` ที่มี `key=API_KEY` ในที่อยู่ [M52] และตารางราคาแสดง Embed เป็น "Unlimited" [M22] หน้าที่อ่านไม่ได้ระบุพารามิเตอร์ครบ ไม่ได้อ่านหน้า "Embedding a map" จึงไม่ยืนยันว่าวาดรัศมีได้หรือไม่ การใช้ต้องมี key ซึ่งต้องมีโปรเจกต์ที่เปิด billing ตามข้อ 3.4
- ไม่ได้ค้นรูปแบบ `geo:` URI และลิงก์ของแอปแผนที่อื่น

## 7. คำถามที่ 6: การคำนวณระยะ

- **สูตรที่ไลบรารีใช้** Leaflet: `CRS.Earth.distance` ใช้สูตร haversine กับรัศมี `R: 6371000` เมตร ("Mean Earth Radius, as recommended for use by the International Union of Geodesy and Geophysics") [M6] เมธอด `distance` ของแผนที่ "By default this measures distance in meters." [M5] MapLibre: `LngLat.distanceTo` "Returns the approximate distance between a pair of coordinates in meters" และ "Uses the Haversine Formula" [M10] Turf: "Calculates the distance between two coordinates in degrees, radians, miles, or kilometers. This uses the Haversine formula to account for global curvature." หน่วยเริ่มต้น `'kilometers'` [M12] Android ใช้ทรงรี: "Distance is defined using the WGS84 ellipsoid." [M48] สูตร haversine เขียนเองได้ในไม่กี่บรรทัดตามซอร์สของ Leaflet [M6] และใช้ได้ทั้งในเบราว์เซอร์และใน Apps Script
- **ความคลาดของสูตรทรงกลม** ตัวอย่างในเอกสารของ MapLibre: นิวยอร์กถึงลอสแอนเจลิสได้ 3,935,751.69 เมตร โดย "\"true distance\" using a non-spherical approximation is ~3966km" [M10] สำหรับระยะสั้นที่ละติจูดของอำเภอสอง **คำนวณเอง**จากพารามิเตอร์ของ WGS84 (a = 6,378,137 เมตร, 1/f = 298.257223563) เทียบกับทรงกลมรัศมี 6,371,008.8 เมตร: แนวเหนือใต้ทรงกลมให้ค่ามากกว่าทรงรีร้อยละ 0.46 แนวตะวันออกตะวันตกน้อยกว่าร้อยละ 0.15 ที่ระยะ 100 เมตรจึงคลาดไม่เกิน 0.46 เมตร ไม่ได้อ้างแหล่งภายนอกสำหรับตัวเลขนี้
- **ความคลาดของตำแหน่งเทียบกับเกณฑ์ 100 เมตร** ตัวเลขจากแหล่ง: โทรศัพท์ในที่โล่ง 4.9 เมตร และแย่ลงใกล้อาคารและต้นไม้ [M49] ค่า `accuracy` ที่เบราว์เซอร์รายงานเป็นรัศมีที่ความเชื่อมั่นร้อยละ 68 [M46, M47] ภาพของ Esri มีความถูกต้องเชิงตำแหน่ง 5 เมตร [M19] ผลที่ตามมาทางคณิตศาสตร์: ระยะระหว่างสองจุดรับความคลาดของทั้งสองจุด ถ้าแต่ละจุดคลาดได้ราว 5 เมตร ระยะที่คำนวณได้คลาดได้ราว 10 เมตรในกรณีแย่ที่สุด การตัดสินว่า "ใน" หรือ "นอก" 100 เมตรจึงไม่แน่นอนเมื่อระยะที่คำนวณได้อยู่ใกล้ 100 เมตรในช่วงเท่ากับผลรวมของค่า `accuracy` ของสองจุด ความคลาดของสูตร (ไม่เกิน 0.46 เมตร) เล็กกว่าความคลาดของตำแหน่งราวสิบเท่าขึ้นไป **ไม่พบ**แหล่งที่ให้ตัวเลขความคลาดของโทรศัพท์ในสภาพหมู่บ้านของไทย และไม่ได้วัดจริง
- ถ้าใช้พิกัดหมู่บ้านจาก [M41] แทนพิกัดบ้าน: ระยะระหว่างจุดของหมู่บ้านที่ใกล้กันที่สุดในอำเภอสองมีมัธยฐาน 480 เมตร และไม่ทราบว่าจุดนั้นอยู่ตรงไหนของหมู่บ้าน จึงใช้ตัดสินระยะ 100 เมตรระหว่างบ้านไม่ได้

## 8. คำถามที่ 7: ข้อจำกัดของการ deploy

### 8.1 Cloudflare Pages

- **ไฟล์** Free plan "up to 20,000 files" ต่อเว็บไซต์ และ "The maximum file size for a single Cloudflare Pages site asset is 25 MiB." ไฟล์ที่ใหญ่กว่าให้ใช้ R2 [M55]
- **header ที่กำหนดเอง** ใช้ไฟล์ `_headers` "in the static asset directory of your project" รูปแบบเป็นบล็อกของที่อยู่ตามด้วยบรรทัด `ชื่อ: ค่า` "You may define up to 100 header rules." และ "Each line in the `_headers` file has a 2,000 character limit." ตัวอย่างในเอกสารมี `Content-Security-Policy: script-src 'self'; frame-ancestors 'none';` และ "Custom headers defined in the `_headers` file are not applied to responses generated by Pages Functions." [M56]
- **header เริ่มต้น** `Access-Control-Allow-Origin: *`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Content-Type-Options: nosniff` และ `Cache-Control: public, max-age=0, must-revalidate` เมื่อแคชได้ [M57]
- **range** "Pages returns `200` responses for HTTP range requests." [M57] (ผลต่อ PMTiles อยู่ในข้อ 3.9)
- **Content-Security-Policy กับแผนที่** ADR-0002 ระบุว่าหน้าเว็บต้องจำกัดแหล่งของสคริปต์ แผนที่เพิ่มแหล่งที่ต้องอนุญาต:
  - แผ่นภาพ raster จากผู้ให้บริการภายนอกโหลดเป็นรูปภาพใน Leaflet จึงต้องอนุญาตโดเมนของผู้ให้บริการใน `img-src` (ข้อสังเกตจากวิธีทำงานของไลบรารี ไม่ได้อ่านจากเอกสารของ Leaflet)
  - MapLibre: เอกสารระบุ directive ที่ต้องมีคือ `worker-src 'self' ;` และ `img-src data: blob: 'self' ;` และ "The worker is auto-detected from the imported module's URL and laundered through a same-origin Blob URL ... Under a strict CSP that disallows blob: in worker-src, set the worker URL explicitly to a same-origin location: maplibregl.setWorkerUrl('/path/to/maplibre-gl-worker.mjs');" [M7] แผ่นข้อมูล รูปแบบแผนที่ และแบบอักษรที่มาจากโดเมนอื่นต้องอยู่ใน `connect-src` ซึ่งเอกสารกล่าวถึงเฉพาะกรณีของ worker ไม่ได้อ่านรายการเต็ม
  - Google Maps JavaScript API และ Longdo Map API โหลดสคริปต์จากโดเมนของผู้ให้บริการ จึงต้องเพิ่มโดเมนนั้นใน `script-src` ไม่ได้อ่านคำแนะนำ CSP ของทั้งสองราย
- repository เป็นสาธารณะ: key ของผู้ให้บริการแผนที่ที่ใช้ในเบราว์เซอร์ถูกส่งถึงผู้ใช้ทุกคนที่เปิดหน้าเว็บอยู่แล้ว ไม่ว่าจะเก็บในค่าตั้งของ Cloudflare Pages หรือไม่ ผู้ให้บริการจำกัดการใช้ key ด้วย URL ของเว็บ: Longdo ผูก key กับ "the URL of your service" [M29] Stadia Maps ตรวจ `Origin` และ `Referer` [M35] และ Google ระบุว่า "it's crucial to restrict your API key for production use" [M24]

### 8.2 Google Apps Script: บริการ `Maps`

- "This service allows scripts to generate static maps, find directions, convert addresses into geocode coordinates, and sample elevations." มีคลาส `Geocoder`, `StaticMap`, `DirectionFinder` และ `ElevationSampler` [M59]
- ใช้ได้โดยไม่มี key: "You are able to use the `Maps` methods with the default quota allowances without providing authentication credentials." เมื่อใส่ key ด้วย `setAuthenticationByApiKey(apiKey)` "quota consumption and billing are charged to the Google Cloud project associated with the provided API key according to the pricing sheet." [M59]
- โควตาต่อวัน บัญชีทั่วไป (gmail.com) และบัญชี Workspace ตามลำดับ: "Static Map render | 1,000 / day | 10,000 / day", "Google Map Geocode calls | 1,000 / day | 10,000 / day", "Google Map Direction query | 1,000 / day | 10,000 / day" [M60]
- หน้าเอกสารของบริการนี้ที่อ่านไม่ระบุข้อตกลงที่ใช้กับผลลัพธ์ **ไม่พบ**ว่าข้อจำกัดการเก็บพิกัดในข้อ 3.4 ใช้กับผลของ `Maps.newGeocoder()` หรือไม่ บริการนี้ทำงานที่ server ไม่ได้แสดงแผนที่แบบโต้ตอบ และภาพจาก `StaticMap` ต้องส่งผ่าน API ของเราไปยังหน้าเว็บ ไม่ได้อ่านว่า `StaticMap` วาดวงกลมได้หรือไม่

## 9. สิ่งที่ไม่พบ และสิ่งที่ยังไม่ได้อ่าน

| เรื่อง | สถานะ | สิ่งที่ต้องทำเพื่อพิสูจน์ |
|---|---|---|
| ราคา เครดิตฟรี และชั้นภาพถ่ายของ GISTDA Sphere | ยังไม่ได้อ่าน หน้าเว็บต้องใช้ JavaScript | เปิด `https://sphere.gistda.or.th/` ด้วยเบราว์เซอร์ หรือสอบถาม GISTDA ว่าหน่วยงานรัฐได้ข้อตกลงต่างจากข้อตกลงมาตรฐานหรือไม่ |
| ราคาและข้อตกลงของ NOSTRA Map | ยังไม่ได้อ่าน หน้าราคาตอบ HTTP 503 | ลองใหม่ภายหลัง |
| ความหมายของ `oct_side15_lat` และ `oct_side15_lon` วันที่เก็บ และ datum | ไม่พบ พจนานุกรมข้อมูลว่าง | สอบถามศูนย์สารสนเทศเพื่อการบริหารงานปกครอง กรมการปกครอง หรือให้เจ้าหน้าที่ของอำเภอเทียบจุดกับที่ตั้งจริง |
| สัญญาอนุญาต "Open Data Common" ของชุด `gis-01` หมายถึงฉบับใด | ไม่พบ | สอบถามกรมการปกครอง หรือ สพร. |
| รหัสและจำนวนหมู่บ้านใน `gis-01` ตรงกับไฟล์สถิติของกรมการปกครองที่ระบบนำเข้าหรือไม่ | ยังไม่ได้ตรวจ | เทียบ `mcode` 85 รหัสกับไฟล์สถิติของอำเภอสอง |
| ขอบเขตหมู่บ้านแบบรูปหลายเหลี่ยมจากแหล่งทางการ | ไม่พบบน data.go.th และ `catalog.dopa.go.th` | ค้นเว็บไซต์ของ GISTDA กรมการพัฒนาชุมชน และกรมที่ดินโดยตรง |
| รหัสตำบลในไฟล์ขอบเขตของ HDX ตรงกับรหัสของกรมการปกครองหรือไม่ | ยังไม่ได้ตรวจ | ดาวน์โหลดไฟล์ตารางของ COD-AB (1.85 MB) แล้วเทียบ |
| โครงสร้าง 43 แฟ้ม: แฟ้ม HOME มีพิกัดบ้านหรือไม่ และหน่วยบริการของอำเภอมีข้อมูลนั้นหรือไม่ | ยังไม่ได้อ่าน | อ่านเอกสารโครงสร้างฉบับล่าสุดของกระทรวงสาธารณสุข และถามหน่วยบริการ (ข้อเท็จจริงของอำเภอ) |
| ความแม่นยำของตำแหน่งจากโทรศัพท์ในสภาพหมู่บ้าน และเมื่อเบราว์เซอร์ไม่ได้ใช้ GPS | ไม่พบตัวเลขจากแหล่งทางการ | วัดจริงในพื้นที่ด้วยโทรศัพท์ของเจ้าหน้าที่ โดยบันทึกค่า `accuracy` |
| รูปแบบลิงก์แชร์ของ Google Maps และการตามลิงก์สั้นจากเบราว์เซอร์ | ไม่พบเอกสารทางการ และยังไม่ได้ทดสอบ | ทดสอบกับลิงก์จริงของสถานที่สาธารณะ |
| พิกัดที่ผู้ใช้ปักหมุดบนแผนที่ของ Google นับเป็น Google Maps Content หรือไม่ และการปักหมุดบ้านบนภาพดาวเทียมเข้าข่าย "trace or digitize" หรือไม่ | ไม่พบข้อความตรง | ต้องให้ผู้มีความรู้ทางกฎหมายอ่านข้อ 3.2.3 หรือสอบถาม Google |
| เอกสาร "Esri World Imagery Uses Permitted" และ ArcGIS Location Platform FAQ (เงื่อนไขของผู้ไม่มีซอฟต์แวร์ Esri, การนับจำนวนฟรีรายเดือน, บัตรเครดิต) | ยังไม่ได้อ่าน | เปิดด้วยเบราว์เซอร์ |
| ข้อตกลงการใช้ฉบับเต็มของ MapTiler, Stadia Maps และ Mapbox และนโยบายความเป็นส่วนตัวของผู้ให้บริการทุกรายยกเว้น OpenStreetMap Foundation | ยังไม่ได้อ่าน | อ่านเมื่อผู้ให้บริการรายนั้นเข้ารอบพิจารณา |
| การนับ map load ของ Google เมื่อเลื่อน ซูม หรือสลับชนิดแผนที่ และพารามิเตอร์ของ Maps Embed API | ไม่พบในหน้าที่อ่าน | อ่านหน้า SKU details และหน้า "Embedding a map" |
| ความละเอียดของภาพถ่ายของ Google, Longdo (Thaichote) และ GISTDA ในอำเภอสอง | ยังไม่ได้ตรวจ | เปิดแผนที่ของแต่ละรายที่พิกัดของหมู่บ้านในอำเภอ |
| การทำงานจริงของแต่ละทางเลือกบนโทรศัพท์ และขนาดหลังรวมเข้ากับแอป | ยังไม่ได้ทดสอบ | สร้างต้นแบบแล้วตรวจด้วย Playwright |
| สัญญาอนุญาต Hippocratic License 2.1 ของ react-leaflet ฉบับเต็ม | อ่านเฉพาะส่วนหัว | อ่านทั้งฉบับก่อนใช้แพ็กเกจนี้ |
| ข้อกฎหมายของไทยเรื่องการส่งตำแหน่งบ้านผู้ป่วยให้ผู้ให้บริการแผนที่ | อยู่นอกขอบเขตของเอกสารนี้ | ดู [`ai-report-drafting-facts.md`](ai-report-drafting-facts.md) ข้อที่ว่าด้วยกฎหมาย และ [`data-retention-governance-facts.md`](data-retention-governance-facts.md) |

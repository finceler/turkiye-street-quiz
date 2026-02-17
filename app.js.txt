// 1) Tokenını buraya yapıştır:
const MAPILLARY_TOKEN = "PASTE_YOUR_MAPILLARY_CLIENT_TOKEN_HERE";

// 2) Türkiye bounding box (yaklaşık):
// lon: 26..45, lat: 36..42
const TR_BBOX = { minLon: 26, maxLon: 45, minLat: 36, maxLat: 42 };

// Oyun ayarları
const SEARCH_RADIUS_M = 2000;       // yakın görsel arama yarıçapı
const MAX_TRIES = 25;               // görüntü bulamazsa kaç kez yeni nokta denensin

let viewer = null;
let round = null;
let guessLatLng = null;

const statusEl = document.getElementById("status");
const btnNew = document.getElementById("new");
const btnCheck = document.getElementById("check");

// Leaflet harita
const map = L.map("map").setView([39.0, 35.0], 5);
L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
  maxZoom: 19,
  attribution: "© OpenStreetMap"
}).addTo(map);

let guessMarker = null;
let answerMarker = null;
let line = null;

map.on("click", (e) => {
  guessLatLng = e.latlng;
  if (guessMarker) guessMarker.setLatLng(guessLatLng);
  else guessMarker = L.marker(guessLatLng).addTo(map);

  btnCheck.disabled = false;
});

function setStatus(msg) { statusEl.textContent = msg; }

function randBetween(a, b) { return a + Math.random() * (b - a); }
function randomTurkeyPoint() {
  return {
    lon: randBetween(TR_BBOX.minLon, TR_BBOX.maxLon),
    lat: randBetween(TR_BBOX.minLat, TR_BBOX.maxLat),
  };
}

function haversineKm(a, b) {
  const R = 6371;
  const dLat = (b.lat - a.lat) * Math.PI/180;
  const dLon = (b.lng - a.lng) * Math.PI/180;
  const s1 = Math.sin(dLat/2) ** 2;
  const s2 = Math.cos(a.lat*Math.PI/180) * Math.cos(b.lat*Math.PI/180) * (Math.sin(dLon/2) ** 2);
  return 2 * R * Math.asin(Math.sqrt(s1 + s2));
}

// Mapillary Graph API: yakın image arama
async function findNearestMapillaryImage({ lon, lat }) {
  // Mapillary API dokümanı: graph.mapillary.com/images ve fields ile çağırma :contentReference[oaicite:8]{index=8}
  const url = new URL("https://graph.mapillary.com/images");
  url.searchParams.set("access_token", MAPILLARY_TOKEN);
  url.searchParams.set("fields", "id,computed_geometry");
  url.searchParams.set("closeto", `${lon},${lat}`);
  url.searchParams.set("radius", `${SEARCH_RADIUS_M}`);
  url.searchParams.set("limit", "1");

  const res = await fetch(url.toString());
  if (!res.ok) throw new Error("Mapillary API hata: " + res.status);
  const json = await res.json();

  const item = json?.data?.[0];
  if (!item?.id) return null;

  // computed_geometry: { type: "Point", coordinates: [lon, lat] }
  const coords = item.computed_geometry?.coordinates;
  const found = coords ? { lon: coords[0], lat: coords[1] } : { lon, lat };

  return { imageId: item.id, found };
}

function resetOverlays() {
  if (guessMarker) { map.removeLayer(guessMarker); guessMarker = null; }
  if (answerMarker) { map.removeLayer(answerMarker); answerMarker = null; }
  if (line) { map.removeLayer(line); line = null; }
  guessLatLng = null;
  btnCheck.disabled = true;
}

function ensureViewer(imageId) {
  if (!viewer) {
    viewer = new mapillary.Viewer({
      accessToken: MAPILLARY_TOKEN,
      container: "viewer",
      imageId
    });
  } else {
    viewer.moveTo(imageId);
  }
}

async function newRound() {
  resetOverlays();
  setStatus("Görüntü aranıyor...");

  for (let i = 0; i < MAX_TRIES; i++) {
    const p = randomTurkeyPoint();
    const found = await findNearestMapillaryImage(p).catch(() => null);
    if (!found) continue;

    round = {
      imageId: found.imageId,
      answer: { lat: found.found.lat, lng: found.found.lon }
    };

    ensureViewer(round.imageId);
    setStatus("Tahmin haritasına tıkla ✨");
    return;
  }

  setStatus("Bu sefer Türkiye içinde görüntü bulamadım. Tekrar dene.");
}

btnNew.addEventListener("click", () => newRound());

btnCheck.addEventListener("click", () => {
  if (!round || !guessLatLng) return;

  const dist = haversineKm(guessLatLng, round.answer);
  const score = Math.max(0, Math.round(5000 - dist * 30));

  answerMarker = L.marker(round.answer).addTo(map).bindPopup("Doğru konum").openPopup();
  line = L.polyline([guessLatLng, round.answer]).addTo(map);

  setStatus(`Mesafe: ${dist.toFixed(1)} km | Skor: ${score}`);
});

newRound();

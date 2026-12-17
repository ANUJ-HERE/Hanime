const express = require('express');
const compression = require('compression');
const path = require('path');
const http = require('http');
const https = require('https');

const app = express();
const PORT = process.env.PORT || 3000;
const API_BASE_URL = (process.env.API_BASE_URL || '').replace(/\/$/, '');

// Gzip compression for faster loads on older mobile devices
app.use(compression());

// Static files with caching
app.use(express.static(path.join(__dirname, 'public'), {
  maxAge: '1d',
  etag: true
}));

// Fallback sample catalog if API_BASE_URL is not configured
const SAMPLE_CATALOG = [
  {
    id: "item-1",
    title: "Neon Horizon: Episode 01",
    category: "Trending",
    duration: "24:10",
    quality: "HD",
    views: "124K",
    thumbnail: "https://picsum.photos/seed/neon1/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  },
  {
    id: "item-2",
    title: "Midnight Drift: Special",
    category: "New",
    duration: "18:45",
    quality: "HD",
    views: "89K",
    thumbnail: "https://picsum.photos/seed/drift2/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  },
  {
    id: "item-3",
    title: "Crimson Sky Chronicles",
    category: "Trending",
    duration: "22:30",
    quality: "1080p",
    views: "210K",
    thumbnail: "https://picsum.photos/seed/crimson3/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  },
  {
    id: "item-4",
    title: "Starlight Echoes OVA",
    category: "Popular",
    duration: "29:15",
    quality: "HD",
    views: "340K",
    thumbnail: "https://picsum.photos/seed/star4/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  },
  {
    id: "item-5",
    title: "Cyber Alleyway Ep. 04",
    category: "New",
    duration: "21:00",
    quality: "720p",
    views: "52K",
    thumbnail: "https://picsum.photos/seed/cyber5/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  },
  {
    id: "item-6",
    title: "Velvet Nightmares Vol. 2",
    category: "Popular",
    duration: "25:40",
    quality: "HD",
    views: "178K",
    thumbnail: "https://picsum.photos/seed/velvet6/480/270",
    streamUrl: "https://www.w3schools.com/html/mov_bbb.mp4"
  }
];

function fetchJson(targetUrl, callback) {
  const client = targetUrl.startsWith('https') ? https : http;
  client.get(targetUrl, { headers: { 'User-Agent': 'SmoothMediaApp/1.0' } }, (res) => {
    let data = '';
    res.on('data', (chunk) => { data += chunk; });
    res.on('end', () => {
      try {
        callback(null, JSON.parse(data));
      } catch (e) {
        callback(e);
      }
    });
  }).on('error', (err) => callback(err));
}

// Catalog endpoint (proxies API_BASE_URL if set, otherwise serves sample catalog)
app.get('/api/catalog', (req, res) => {
  const q = (req.query.q || '').toLowerCase();
  const cat = (req.query.category || 'All');

  if (API_BASE_URL) {
    const remoteUrl = API_BASE_URL + '/catalog?q=' + encodeURIComponent(q) + '&category=' + encodeURIComponent(cat);
    return fetchJson(remoteUrl, (err, data) => {
      if (err) {
        return res.status(502).json({ error: 'Upstream API error', items: SAMPLE_CATALOG });
      }
      res.json(data);
    });
  }

  const filtered = SAMPLE_CATALOG.filter((item) => {
    const matchCat = cat === 'All' || item.category === cat;
    const matchQ = !q || item.title.toLowerCase().indexOf(q) !== -1;
    return matchCat && matchQ;
  });

  res.json({ items: filtered });
});

app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

app.listen(PORT, () => {
  console.log('Server running on port ' + PORT);
});

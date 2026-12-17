const express = require('express');
const compression = require('compression');
const axios = require('axios');
const cheerio = require('cheerio');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(compression());
app.use(express.static(path.join(__dirname, 'public'), { maxAge: '1d', etag: true }));

const HEADERS = {
  'User-Agent': 'Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Mobile Safari/537.36',
  'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
  'Accept-Language': 'en-US,en;q=0.5'
};

// Simple in-memory cache (5 mins) to keep Render fast and avoid rate limits
const cache = new Map();
function getCache(key) {
  const entry = cache.get(key);
  if (entry && Date.now() - entry.time < 300000) return entry.data;
  return null;
}
function setCache(key, data) {
  cache.set(key, { time: Date.now(), data });
  if (cache.size > 100) cache.delete(cache.keys().next().value);
}

// Image proxy to bypass hotlink protection & fix broken thumbnails on Android 5.1.1
app.get('/api/img', async (req, res) => {
  const url = req.query.url;
  if (!url) return res.status(400).end();
  try {
    const referer = url.includes('hentaihaven') ? 'https://hentaihaven.xxx/' :
                    url.includes('hanimu') ? 'https://hanimu.tv/' : 'https://hanime.tv/';
    const response = await axios.get(url, {
      responseType: 'stream',
      timeout: 8000,
      headers: { ...HEADERS, Referer: referer }
    });
    res.set('Content-Type', response.headers['content-type'] || 'image/jpeg');
    res.set('Cache-Control', 'public, max-age=86400');
    response.data.pipe(res);
  } catch (e) {
    res.status(404).end();
  }
});

// 1. Scraper: hentaihaven.xxx
async function scrapeHH(q, page = 1) {
  const url = q
    ? `https://hentaihaven.xxx/?s=${encodeURIComponent(q)}&post_type=wp-manga`
    : `https://hentaihaven.xxx/page/${page}/`;
  const { data } = await axios.get(url, { headers: HEADERS, timeout: 10000 });
  const $ = cheerio.load(data);
  const items = [];

  $('.page-item-detail, .c-tabs-item__content').each((_, el) => {
    const $el = $(el);
    const link = $el.find('a').first().attr('href') || '';
    const title = ($el.find('.post-title a, h3 a, h4 a').first().text() || $el.find('a').attr('title') || '').trim();
    const imgEl = $el.find('img').first();
    const thumb = imgEl.attr('data-src') || imgEl.attr('data-lazy-src') || imgEl.attr('src') || '';
    const meta = $el.find('.chapter a, .post-on, .score').first().text().trim() || 'HD';
    if (title && link) {
      items.push({
        id: Buffer.from(link).toString('base64'),
        source: 'hh',
        title,
        url: link,
        thumbnail: thumb ? `/api/img?url=${encodeURIComponent(thumb)}` : '',
        badge: meta.slice(0, 12) || 'HD'
      });
    }
  });
  return items;
}

// 2. Scraper: hanimu.tv
async function scrapeHanimu(q, page = 1) {
  const url = q
    ? `https://hanimu.tv/?s=${encodeURIComponent(q)}`
    : `https://hanimu.tv/page/${page}/`;
  const { data } = await axios.get(url, { headers: HEADERS, timeout: 10000 });
  const $ = cheerio.load(data);
  const items = [];

  $('article, .video-block, .item, .post').each((_, el) => {
    const $el = $(el);
    const a = $el.find('a').first();
    const link = a.attr('href') || '';
    const title = ($el.find('h2, h3, .title').first().text() || a.attr('title') || '').trim();
    const imgEl = $el.find('img').first();
    const thumb = imgEl.attr('data-src') || imgEl.attr('src') || '';
    const dur = $el.find('.duration, .time, .badge').first().text().trim() || 'HD';
    if (title && link && !items.some(i => i.url === link)) {
      items.push({
        id: Buffer.from(link).toString('base64'),
        source: 'hanimu',
        title,
        url: link,
        thumbnail: thumb ? `/api/img?url=${encodeURIComponent(thumb)}` : '',
        badge: dur.slice(0, 10)
      });
    }
  });
  return items;
}

// 3. Scraper: hanime.tv (inspired by hanimebeast/hanime API structure)
async function scrapeHanime(q, page = 0) {
  const payload = {
    search_text: q || '',
    tags: [],
    tags_mode: 'AND',
    brands: [],
    blacklist: [],
    order_by: 'created_at_unix',
    ordering: 'desc',
    page: Math.max(0, Number(page) - 1)
  };
  const { data } = await axios.post('https://search.htv-services.com/', payload, {
    headers: { 'Content-Type': 'application/json', 'User-Agent': HEADERS['User-Agent'] },
    timeout: 10000
  });
  const hits = JSON.parse(data.hits || '[]');
  return hits.map(h => ({
    id: h.slug,
    source: 'hanime',
    title: h.name,
    url: `https://hanime.tv/videos/hentai/${h.slug}`,
    thumbnail: h.cover_url ? `/api/img?url=${encodeURIComponent(h.cover_url)}` : '',
    badge: h.is_censored ? 'CEN' : 'UNCEN',
    views: h.views ? `${Math.round(h.views / 1000)}K` : ''
  }));
}

// Catalog API
app.get('/api/list', async (req, res) => {
  const source = req.query.source || 'hanime';
  const q = (req.query.q || '').trim();
  const page = parseInt(req.query.page, 10) || 1;
  const cacheKey = `${source}:${q}:${page}`;

  const cached = getCache(cacheKey);
  if (cached) return res.json({ items: cached });

  try {
    let items = [];
    if (source === 'hh') items = await scrapeHH(q, page);
    else if (source === 'hanimu') items = await scrapeHanimu(q, page);
    else items = await scrapeHanime(q, page);

    setCache(cacheKey, items);
    res.json({ items });
  } catch (err) {
    res.status(502).json({ error: 'Source blocked or unreachable: ' + err.message, items: [] });
  }
});

// Watch / Stream Resolver API
app.get('/api/watch', async (req, res) => {
  const source = req.query.source || 'hanime';
  const id = req.query.id || '';
  if (!id) return res.status(400).json({ error: 'Missing id' });

  try {
    if (source === 'hanime') {
      const { data } = await axios.get(`https://hanime.tv/api/v8/video?id=${encodeURIComponent(id)}`, {
        headers: HEADERS,
        timeout: 10000
      });
      const streams = [];
      const servers = data.videos_manifest?.servers || [];
      for (const srv of servers) {
        for (const st of srv.streams || []) {
          if (st.url) {
            streams.push({ label: `${st.height}p`, url: st.url, type: st.url.includes('.m3u8') ? 'hls' : 'mp4' });
          }
        }
      }
      return res.json({
        title: data.hentai_video?.name || id,
        streams,
        embedUrl: `https://hanime.tv/videos/hentai/${id}`
      });
    }

    // For hh & hanimu: fetch page and extract iframe or direct mp4/m3u8
    const targetUrl = Buffer.from(id, 'base64').toString('utf8');
    const { data } = await axios.get(targetUrl, { headers: HEADERS, timeout: 10000 });
    const $ = cheerio.load(data);

    let embedUrl = $('iframe[src*="player"], iframe[src*="embed"], .player iframe, iframe').first().attr('src') || '';
    const mp4Match = data.match(/https?:\/\/[^"'\s]+\.(?:mp4|m3u8)[^"'\s]*/i);
    const streams = mp4Match ? [{ label: 'Direct', url: mp4Match[0], type: mp4Match[0].includes('.m3u8') ? 'hls' : 'mp4' }] : [];

    // If HH manga/series page, grab first episode link if no player on main page
    if (!embedUrl && !streams.length && source === 'hh') {
      const epLink = $('.wp-manga-chapter a').first().attr('href');
      if (epLink) {
        const epRes = await axios.get(epLink, { headers: HEADERS, timeout: 10000 });
        const $ep = cheerio.load(epRes.data);
        embedUrl = $ep('iframe').first().attr('src') || '';
      }
    }

    res.json({ title: $('h1').first().text().trim() || 'Video', streams, embedUrl: embedUrl || targetUrl });
  } catch (err) {
    res.status(502).json({ error: 'Could not extract stream: ' + err.message, streams: [] });
  }
});

app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

app.listen(PORT, () => console.log('Phantom Stream live on port ' + PORT));

/* Strict ES5 - 100% Android 5.1.1 Compatible */
(function () {
  var grid = document.getElementById('grid');
  var statusEl = document.getElementById('status');
  var searchEl = document.getElementById('searchInput');
  var tabsEl = document.getElementById('sourceTabs');
  var prevBtn = document.getElementById('prevBtn');
  var nextBtn = document.getElementById('nextBtn');
  var pageNum = document.getElementById('pageNum');
  var sheet = document.getElementById('sheet');
  var sheetBg = document.getElementById('sheetBg');
  var closeSheet = document.getElementById('closeSheet');
  var sheetTitle = document.getElementById('sheetTitle');
  var playerBox = document.getElementById('playerBox');
  var qualityBar = document.getElementById('qualityBar');

  var currentSrc = 'hanime';
  var currentPage = 1;
  var searchTimer = null;

  function setStatus(msg) {
    statusEl.textContent = msg;
    statusEl.style.display = msg ? 'block' : 'none';
  }

  function loadList() {
    var q = searchEl.value || '';
    setStatus('Loading...');
    grid.innerHTML = '';
    pageNum.textContent = currentPage;
    prevBtn.disabled = currentPage <= 1;

    var xhr = new XMLHttpRequest();
    xhr.open('GET', '/api/list?source=' + encodeURIComponent(currentSrc) + '&q=' + encodeURIComponent(q) + '&page=' + currentPage, true);
    xhr.onreadystatechange = function () {
      if (xhr.readyState === 4) {
        if (xhr.status >= 200 && xhr.status < 300) {
          try {
            var res = JSON.parse(xhr.responseText);
            render(res.items || []);
          } catch (e) {
            setStatus('Parse error.');
          }
        } else {
          setStatus('Source unavailable or blocked. Try another tab.');
        }
      }
    };
    xhr.send();
  }

  function render(items) {
    if (!items.length) {
      setStatus('No results found.');
      return;
    }
    setStatus('');
    var frag = document.createDocumentFragment();
    for (var i = 0; i < items.length; i++) {
      (function (item) {
        var card = document.createElement('div');
        card.className = 'card';

        var box = document.createElement('div');
        box.className = 'card-box';
        box.onclick = function () { openVideo(item); };

        var tw = document.createElement('div');
        tw.className = 'thumb-wrap';

        var img = document.createElement('img');
        img.className = 'thumb';
        img.alt = item.title;
        img.onload = function () { img.className = 'thumb ok'; };
        img.src = item.thumbnail;

        var badge = document.createElement('span');
        badge.className = 'badge';
        badge.textContent = item.badge || 'HD';

        tw.appendChild(img);
        tw.appendChild(badge);

        var t = document.createElement('div');
        t.className = 'title';
        t.textContent = item.title;

        box.appendChild(tw);
        box.appendChild(t);
        card.appendChild(box);
        frag.appendChild(card);
      })(items[i]);
    }
    grid.appendChild(frag);
  }

  function openVideo(item) {
    sheetTitle.textContent = item.title;
    playerBox.innerHTML = '<div style="padding:80px 0;text-align:center;color:#8e8e93;">Extracting stream...</div>';
    qualityBar.innerHTML = '';
    sheet.style.display = 'block';

    var xhr = new XMLHttpRequest();
    xhr.open('GET', '/api/watch?source=' + encodeURIComponent(item.source) + '&id=' + encodeURIComponent(item.id), true);
    xhr.onreadystatechange = function () {
      if (xhr.readyState === 4) {
        if (xhr.status >= 200 && xhr.status < 300) {
          try {
            var data = JSON.parse(xhr.responseText);
            mountPlayer(data);
          } catch (e) {
            playerBox.innerHTML = '<div style="padding:40px;text-align:center;">Failed to load stream.</div>';
          }
        } else {
          playerBox.innerHTML = '<div style="padding:40px;text-align:center;">Stream blocked by host.</div>';
        }
      }
    };
    xhr.send();
  }

  function mountPlayer(data) {
    playerBox.innerHTML = '';
    qualityBar.innerHTML = '';

    if (data.streams && data.streams.length) {
      var video = document.createElement('video');
      video.controls = true;
      video.setAttribute('playsinline', '');
      video.setAttribute('webkit-playsinline', '');
      video.src = data.streams[0].url;
      playerBox.appendChild(video);

      for (var i = 0; i < data.streams.length; i++) {
        (function (st, idx) {
          var btn = document.createElement('button');
          btn.className = idx === 0 ? 'q-btn active' : 'q-btn';
          btn.textContent = st.label;
          btn.onclick = function () {
            var all = qualityBar.getElementsByClassName('q-btn');
            for (var j = 0; j < all.length; j++) all[j].className = 'q-btn';
            btn.className = 'q-btn active';
            video.src = st.url;
            video.play();
          };
          qualityBar.appendChild(btn);
        })(data.streams[i], i);
      }
      try { video.play(); } catch (e) {}
    } else if (data.embedUrl) {
      var iframe = document.createElement('iframe');
      iframe.src = data.embedUrl;
      iframe.allowFullscreen = true;
      playerBox.appendChild(iframe);
    } else {
      playerBox.innerHTML = '<div style="padding:40px;text-align:center;color:#8e8e93;">No playable stream found.</div>';
    }
  }

  function closePlayer() {
    playerBox.innerHTML = '';
    sheet.style.display = 'none';
  }

  closeSheet.onclick = closePlayer;
  sheetBg.onclick = closePlayer;

  tabsEl.onclick = function (e) {
    var t = e.target || e.srcElement;
    if (t.className.indexOf('tab') === -1) return;
    var all = tabsEl.getElementsByClassName('tab');
    for (var i = 0; i < all.length; i++) all[i].className = 'tab';
    t.className = 'tab active';
    currentSrc = t.getAttribute('data-src');
    currentPage = 1;
    loadList();
  };

  searchEl.oninput = function () {
    if (searchTimer) clearTimeout(searchTimer);
    searchTimer = setTimeout(function () {
      currentPage = 1;
      loadList();
    }, 350);
  };

  prevBtn.onclick = function () {
    if (currentPage > 1) { currentPage--; loadList(); window.scrollTo(0, 0); }
  };
  nextBtn.onclick = function () {
    currentPage++; loadList(); window.scrollTo(0, 0);
  };

  loadList();
})();

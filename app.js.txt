/* Strict ES5 for 100% Android 5.1.1 Stock Browser / Legacy WebView Compatibility */
(function () {
  var gridEl = document.getElementById('grid');
  var emptyEl = document.getElementById('emptyState');
  var searchEl = document.getElementById('searchInput');
  var catBar = document.getElementById('categoryBar');
  var modalEl = document.getElementById('playerModal');
  var backdropEl = document.getElementById('modalBackdrop');
  var closeBtn = document.getElementById('closeModal');
  var videoEl = document.getElementById('videoPlayer');
  var titleEl = document.getElementById('playerTitle');
  var metaEl = document.getElementById('playerMeta');

  var currentCat = 'All';
  var searchTimer = null;

  function loadCatalog() {
    var q = searchEl.value || '';
    var url = '/api/catalog?category=' + encodeURIComponent(currentCat) + '&q=' + encodeURIComponent(q);

    var xhr = new XMLHttpRequest();
    xhr.open('GET', url, true);
    xhr.onreadystatechange = function () {
      if (xhr.readyState === 4) {
        if (xhr.status >= 200 && xhr.status < 300) {
          try {
            var res = JSON.parse(xhr.responseText);
            renderGrid(res.items || []);
          } catch (e) {
            renderGrid([]);
          }
        }
      }
    };
    xhr.send();
  }

  function renderGrid(items) {
    gridEl.innerHTML = '';
    if (!items.length) {
      emptyEl.style.display = 'block';
      return;
    }
    emptyEl.style.display = 'none';

    var frag = document.createDocumentFragment();
    for (var i = 0; i < items.length; i++) {
      (function (item) {
        var card = document.createElement('div');
        card.className = 'card';

        var inner = document.createElement('div');
        inner.className = 'card-inner';
        inner.onclick = function () { openPlayer(item); };

        var thumbBox = document.createElement('div');
        thumbBox.className = 'thumb-box';

        var img = document.createElement('img');
        img.className = 'thumb-img';
        img.alt = item.title;
        img.onload = function () { img.className = 'thumb-img loaded'; };
        img.src = item.thumbnail;

        var hd = document.createElement('span');
        hd.className = 'badge-hd';
        hd.textContent = item.quality || 'HD';

        var dur = document.createElement('span');
        dur.className = 'badge-dur';
        dur.textContent = item.duration || '00:00';

        thumbBox.appendChild(img);
        thumbBox.appendChild(hd);
        thumbBox.appendChild(dur);

        var info = document.createElement('div');
        info.className = 'card-info';

        var t = document.createElement('div');
        t.className = 'card-title';
        t.textContent = item.title;

        var sub = document.createElement('div');
        sub.className = 'card-sub';
        sub.textContent = (item.category || 'Video') + ' • ' + (item.views || '0') + ' views';

        info.appendChild(t);
        info.appendChild(sub);

        inner.appendChild(thumbBox);
        inner.appendChild(info);
        card.appendChild(inner);
        frag.appendChild(card);
      })(items[i]);
    }
    gridEl.appendChild(frag);
  }

  function openPlayer(item) {
    titleEl.textContent = item.title;
    metaEl.textContent = (item.quality || 'HD') + ' • ' + (item.duration || '') + ' • ' + (item.views || '') + ' views';
    videoEl.src = item.streamUrl || '';
    modalEl.style.display = 'block';
    try {
      videoEl.play();
    } catch (e) {}
  }

  function closePlayer() {
    try {
      videoEl.pause();
    } catch (e) {}
    videoEl.removeAttribute('src');
    videoEl.load();
    modalEl.style.display = 'none';
  }

  closeBtn.onclick = closePlayer;
  backdropEl.onclick = closePlayer;

  searchEl.oninput = function () {
    if (searchTimer) clearTimeout(searchTimer);
    searchTimer = setTimeout(loadCatalog, 250);
  };

  catBar.onclick = function (e) {
    var target = e.target || e.srcElement;
    if (target.className.indexOf('pill') === -1) return;
    var pills = catBar.getElementsByClassName('pill');
    for (var i = 0; i < pills.length; i++) {
      pills[i].className = 'pill';
    }
    target.className = 'pill active';
    currentCat = target.getAttribute('data-cat') || 'All';
    loadCatalog();
  };

  loadCatalog();
})();

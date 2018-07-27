```javascript

const staticAssets = [
    '/',
    '/assets/css/',
    '/assets/img',
    '/assets/js',
    '/assets/js/jquery-2.1.4.min.js',
    '/assets/fonts',
    '/assets/modules',
    '/API.js',
    '/index.html',
    '/user_news.html',
    '/popular_news.html',
    '/images/icons',
    ];

    var CACHE = 'cache-and-update';

self.addEventListener('install', async event => {
    const cache = await caches.open('news-static');
    cache.addAll(staticAssets);
    event.waitUntil(precache());
});

self.addEventListener('fetch',event =>{
    const req = event.request;
    const url = new URL(req.url);
    if( url.origin == location.origin)
    {
        event.respondWith(cacheFirst(req));
    }
    else{
        event.respondWith(networkFirst(req));
    }

    event.waitUntil(update(event.request));
});

async function cacheFirst(req){
    const cachedResponse = await caches.match(req);
    return cachedResponse || fetch(req);
} 

async function networkFirst(req){
    const cache = await caches.open('new-dynamic');
    try{
        const res = await fetch(req);
        cache.put(req, res.clone());
        return res;
    }
    catch(error){
        const cachedResponse = await cache.match(req);
        return cachedResponse ;
      }
}

function update(request) {
    return caches.open(CACHE).then(function (cache) {
      return fetch(request).then(function (response) {
        return cache.put(request, response);
      });
    });
  }

  function precache() {
    return caches.open(CACHE).then(function (cache) {
      return cache.addAll(staticAssets);
    });
  }
```javascript
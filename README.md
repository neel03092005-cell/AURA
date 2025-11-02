# AURA
// Improved frontend script: theme toggle, product rendering, cart, filters, mock feed, GSAP animations, accessibility, and defensive guards.
// - Saves theme & cart to localStorage
// - Uses event delegation for dynamically created buttons
// - Adds error handling for DOM lookups and fetch
// - Implements a simple filter system
// - Adds ARIA attributes where relevant
// - Uses GSAP timeline for coordinated entrance animations

// ----- Helpers -----
const q = (sel, root = document) => root.querySelector(sel);
const qAll = (sel, root = document) => Array.from(root.querySelectorAll(sel));

// ----- Theme Toggle (Dark/Light) -----
const themeToggle = q('#theme-toggle');
const THEME_KEY = 'site-theme';

function applyTheme(theme) {
  if (theme === 'dark') {
    document.documentElement.classList.add('dark');
    if (themeToggle) themeToggle.textContent = '☀️';
  } else {
    document.documentElement.classList.remove('dark');
    if (themeToggle) themeToggle.textContent = '🌙';
  }
}

// initialize theme from localStorage or system preference
(function initTheme() {
  try {
    const saved = localStorage.getItem(THEME_KEY);
    if (saved) {
      applyTheme(saved);
    } else {
      const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
      applyTheme(prefersDark ? 'dark' : 'light');
    }
  } catch (err) {
    // localStorage may be unavailable in some environments
    console.warn('Could not access localStorage for theme', err);
    applyTheme('light');
  }
})();

if (themeToggle) {
  themeToggle.addEventListener('click', () => {
    const isDark = document.documentElement.classList.toggle('dark');
    const newTheme = isDark ? 'dark' : 'light';
    try { localStorage.setItem(THEME_KEY, newTheme); } catch (e) {}
    themeToggle.textContent = isDark ? '☀️' : '🌙';
  });
}

// ----- Mock Product Data -----
const products = [
  { id: 1, name: "Neon Earrings", price: 25, img: "assets/product1.jpg", category: "earrings" },
  { id: 2, name: "Glowing Necklace", price: 45, img: "assets/product2.jpg", category: "necklaces" },
  { id: 3, name: "Holographic Ring", price: 15, img: "assets/product3.jpg", category: "rings" },
  { id: 4, name: "Statement Hoops", price: 30, img: "assets/product4.jpg", category: "earrings" },
  // add more objects as needed
];

// ----- Rendering Featured Products -----
const featuredContainer = q('#featured-products');

function productCardHTML(product) {
  // Using template strings to create markup; note: when inserting into DOM, use innerHTML safely with known data
  return `
    <img src="${product.img}" alt="${product.name}" class="w-full h-48 object-cover rounded mb-4" loading="lazy">
    <h4 class="text-xl font-semibold mb-2">${product.name}</h4>
    <p class="text-lg mb-4">$${product.price.toFixed(2)}</p>
    <div class="product-actions flex items-center justify-between">
      <button class="add-to-cart bg-pink-500 text-white px-4 py-2 rounded hover:bg-pink-600 transition" data-product-id="${product.id}" aria-label="Add ${product.name} to cart">
        Add to Cart
      </button>
      <div class="flex space-x-2" role="group" aria-label="Share ${product.name}">
        <button class="share-btn" data-platform="instagram" data-product-id="${product.id}" aria-label="Share on Instagram">IG</button>
        <button class="share-btn" data-platform="tiktok" data-product-id="${product.id}" aria-label="Share on TikTok">TT</button>
      </div>
    </div>
  `;
}

function renderProducts(list) {
  if (!featuredContainer) return;
  featuredContainer.innerHTML = ''; // clear
  list.forEach(product => {
    const card = document.createElement('div');
    card.className = 'product-card bg-white dark:bg-gray-700 p-6 rounded-lg shadow-md';
    card.innerHTML = productCardHTML(product);
    // add data attributes to the card for filtering
    card.setAttribute('data-category', product.category);
    featuredContainer.appendChild(card);
  });

  // animate new items with GSAP (if available)
  if (window.gsap) {
    gsap.from('#featured-products .product-card', { duration: 0.8, y: 30, opacity: 0, stagger: 0.12 });
  }
}

// initial render
renderProducts(products);

// ----- Cart (Simple, persisted) -----
const CART_KEY = 'site-cart';
const cartCountEl = q('#cart-count');
let cart = { items: {} }; // { productId: qty }

function loadCart() {
  try {
    const raw = localStorage.getItem(CART_KEY);
    if (raw) cart = JSON.parse(raw);
  } catch (e) {
    console.warn('Could not read cart from localStorage', e);
  }
  updateCartUI();
}

function saveCart() {
  try {
    localStorage.setItem(CART_KEY, JSON.stringify(cart));
  } catch (e) {
    // ignore
  }
}

function cartTotalCount() {
  return Object.values(cart.items).reduce((s, n) => s + n, 0);
}

function updateCartUI() {
  if (!cartCountEl) return;
  cartCountEl.textContent = cartTotalCount();
}

// initialize cart
loadCart();

// Use event delegation for add-to-cart (handles dynamically created buttons)
const root = document; // scope for delegation
root.addEventListener('click', (ev) => {
  const addBtn = ev.target.closest && ev.target.closest('.add-to-cart');
  if (addBtn) {
    const id = String(addBtn.dataset.productId);
    if (!id) return;
    cart.items[id] = (cart.items[id] || 0) + 1;
    saveCart();
    updateCartUI();

    // small GSAP feedback animation (if available)
    if (window.gsap) {
      gsap.to(addBtn, { scale: 1.08, duration: 0.14, yoyo: true, repeat: 1 });
    }
    // optional: brief accessible notification
    announceToA11y(`Added ${q(`.product-card button[data-product-id="${id}"]`)?.closest('.product-card')?.querySelector('h4')?.textContent || 'item'} to cart.`);
  }

  // share buttons
  const shareBtn = ev.target.closest && ev.target.closest('.share-btn');
  if (shareBtn) {
    const platform = shareBtn.dataset.platform;
    const id = shareBtn.dataset.productId;
    handleShare(platform, id);
  }
});

// small function to announce to screen-readers (aria-live)
function announceToA11y(message) {
  let region = q('#a11y-announcer');
  if (!region) {
    region = document.createElement('div');
    region.id = 'a11y-announcer';
    region.setAttribute('role', 'status');
    region.setAttribute('aria-live', 'polite');
    region.className = 'sr-only';
    document.body.appendChild(region);
  }
  region.textContent = message;
}

function handleShare(platform, productId) {
  // This is a mock; in a real app you'd open share dialog or SDK integration
  const product = products.find(p => String(p.id) === String(productId));
  const name = product ? product.name : 'this product';
  announceToA11y(`Preparing to share ${name} on ${platform}.`);
  // For a nicer UX, open a new window with a prefilled share URL (platform-specific)
  // Example (just illustrative, not functional without valid URLs):
  // window.open(shareUrl, '_blank', 'noopener');
}

// ----- Product Filters -----
const filterButtons = qAll('.filter-btn');
let activeFilter = 'all';

function applyFilter(filter) {
  activeFilter = filter;
  if (!featuredContainer) return;
  const cards = qAll('.product-card', featuredContainer);
  cards.forEach(card => {
    const cat = card.getAttribute('data-category') || '';
    const matches = filter === 'all' || cat === filter;
    card.style.display = matches ? '' : 'none';
  });

  // Accessibility / active states
  filterButtons.forEach(btn => {
    if (btn.dataset.filter === filter) {
      btn.setAttribute('aria-pressed', 'true');
      btn.classList.add('active-filter');
    } else {
      btn.setAttribute('aria-pressed', 'false');
      btn.classList.remove('active-filter');
    }
  });

  // optional small animation when filters are applied
  if (window.gsap) {
    gsap.fromTo(
      '#featured-products .product-card',
      { opacity: 0, y: 10 },
      { duration: 0.45, opacity: 1, y: 0, stagger: 0.06, filter: 'none', clearProps: 'all' }
    );
  }
}

// wire filter buttons (defensive)
if (filterButtons.length) {
  filterButtons.forEach(btn => {
    btn.setAttribute('role', 'button');
    btn.addEventListener('click', () => {
      const f = btn.dataset.filter || 'all';
      applyFilter(f);
    });
  });
} else {
  // If no filter buttons are present in the DOM, do nothing.
}

// ----- Trending Feed (Mocked fetch with graceful fallback) -----
const feedContainer = q('#trending-carousel');

async function loadMockFeed() {
  if (!feedContainer) return;
  try {
    // NOTE: Real Instagram/TikTok APIs require server-side auth and are not called directly from client JS.
    // Here we show a mock fetch from a sample JSON endpoint or local file. Replace endpoint as needed.
    const resp = await fetch('/mock/trending-feed.json', { cache: 'no-store' });
    if (!resp.ok) throw new Error('Network response not ok');
    const data = await resp.json();
    data.forEach(item => {
      const img = document.createElement('img');
      img.src = item.url;
      img.alt = item.alt || 'Trending item';
      img.className = 'w-64 h-64 object-cover rounded mr-4';
      img.loading = 'lazy';
      feedContainer.appendChild(img);
    });
  } catch (err) {
    // fallback: render local placeholders
    console.warn('Could not load trending feed:', err);
    // Create a couple of placeholders
    for (let i = 0; i < 3; i++) {
      const placeholder = document.createElement('div');
      placeholder.className = 'w-64 h-64 bg-gray-200 dark:bg-gray-600 rounded mr-4 flex items-center justify-center';
      placeholder.textContent = 'Trending';
      feedContainer.appendChild(placeholder);
    }
  }
}

loadMockFeed();

// ----- GSAP Page Entrance Animations (coordinated) -----
if (window.gsap) {
  const tl = gsap.timeline();
  const heroH2 = q('#hero h2');
  const heroP = q('#hero p');
  if (heroH2) tl.from(heroH2, { duration: 0.9, y: 40, opacity: 0 });
  if (heroP) tl.from(heroP, { duration: 0.7, y: 20, opacity: 0 }, '-=0.4');

  // Stagger product cards if they exist
  const cards = qAll('#featured-products .product-card');
  if (cards.length) tl.from(cards, { duration: 0.8, opacity: 0, y: 20, stagger: 0.12 }, '-=0.5');
}

// ----- Accessibility: keyboard focus styles for dynamically created buttons -----
document.addEventListener('keydown', (e) => {
  if (e.key === 'Tab') document.body.classList.add('user-is-tabbing');
});

// ----- Expose some helpers for debugging (optional) -----
window.__site = {
  products,
  cart,
  applyFilter,
  renderProducts,
  saveCart,
  loadCart,
};

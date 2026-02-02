# PropertyPro v1 - Quick Implementation Reference

## 🚀 Quick Start

### 1. Replace Your base.html
Location: `templates/base.html`

The new base.html includes:
- ✅ Tailwind CSS via CDN
- ✅ Sidebar navigation with mobile support
- ✅ Custom color scheme (#006D77 primary)
- ✅ Profile dropdown
- ✅ Flash messages with Tailwind styling

### 2. Update Your Dashboards
- `dashboard_manager.html` - Manager view with activity feed
- `dashboard_owner.html` - Owner view with charts

## 📋 Key Code Snippets

### Sidebar Navigation HTML
```html
<aside id="sidebar" class="fixed top-0 left-0 z-40 w-64 h-screen bg-primary text-white">
    <!-- Logo -->
    <div class="p-6 border-b border-primary-dark/30">
        <a href="/dashboard" class="flex items-center">
            <div class="w-10 h-10 bg-white rounded-lg">
                <!-- Icon -->
            </div>
            <span class="text-2xl font-display font-bold">PropertyPro</span>
        </a>
    </div>
    
    <!-- Navigation Links -->
    <nav class="flex-1 px-3 py-6 space-y-1">
        <a href="/dashboard" class="flex items-center px-4 py-3 rounded-lg hover:bg-primary-dark">
            <!-- Icon + Text -->
        </a>
    </nav>
    
    <!-- Profile Section -->
    <div class="p-4 border-t border-primary-dark/30">
        <!-- Profile dropdown -->
    </div>
</aside>
```

### Mobile Menu Toggle JavaScript
```javascript
const sidebar = document.getElementById('sidebar');
const mobileMenuBtn = document.getElementById('mobileMenuBtn');
const mobileOverlay = document.getElementById('mobileOverlay');

function toggleMobileMenu() {
    sidebar.classList.toggle('-translate-x-full');
    mobileOverlay.classList.toggle('hidden');
}

mobileMenuBtn.addEventListener('click', toggleMobileMenu);
```

### Stat Card Component
```html
<div class="bg-gradient-to-br from-green-500 to-green-600 rounded-xl shadow-lg p-6 text-white card-hover">
    <div class="flex items-center justify-between mb-4">
        <div class="p-3 bg-white/20 rounded-lg backdrop-blur-sm">
            <svg class="w-8 h-8"><!-- Icon --></svg>
        </div>
    </div>
    <p class="text-green-100 text-sm font-medium mb-1">Total Revenue</p>
    <h3 class="text-3xl font-bold mb-2">KES 1,234,567</h3>
    <div class="flex items-center text-sm">
        <svg class="w-4 h-4 mr-1"><!-- Icon --></svg>
        <span class="font-medium">+8.2%</span>
        <span class="ml-1 text-green-100">this month</span>
    </div>
</div>
```

### Table Layout
```html
<div class="bg-white rounded-xl shadow-sm border border-gray-100">
    <div class="px-6 py-4 border-b border-gray-100">
        <h2 class="text-lg font-semibold text-gray-900">Table Title</h2>
    </div>
    <div class="overflow-x-auto">
        <table class="w-full">
            <thead class="bg-gray-50">
                <tr>
                    <th class="px-6 py-3 text-left text-xs font-semibold text-gray-600 uppercase">
                        Column
                    </th>
                </tr>
            </thead>
            <tbody class="divide-y divide-gray-100">
                <tr class="hover:bg-gray-50 transition-colors">
                    <td class="px-6 py-4 text-sm">Data</td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
```

### Chart.js Setup (Revenue Chart)
```javascript
const revenueCtx = document.getElementById('revenueChart').getContext('2d');
new Chart(revenueCtx, {
    type: 'line',
    data: {
        labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
        datasets: [{
            label: 'Revenue (KES)',
            data: [750000, 820000, 780000, 850000, 890000, 920000, 870000, 910000, 950000, 980000, 1020000, 1050000],
            borderColor: '#006D77',
            backgroundColor: 'rgba(0, 109, 119, 0.1)',
            tension: 0.4,
            fill: true,
            borderWidth: 3
        }]
    },
    options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
            legend: { display: false },
            tooltip: {
                backgroundColor: '#1f2937',
                padding: 12,
                cornerRadius: 8
            }
        },
        scales: {
            y: {
                beginAtZero: false,
                grid: { color: '#f3f4f6' },
                ticks: {
                    callback: (value) => 'KES ' + (value / 1000) + 'K'
                }
            },
            x: {
                grid: { display: false }
            }
        }
    }
});
```

## 🎨 Tailwind Configuration
```html
<script>
    tailwind.config = {
        theme: {
            extend: {
                colors: {
                    primary: {
                        DEFAULT: '#006D77',
                        dark: '#00565D',
                        light: '#83C5BE'
                    },
                    secondary: {
                        DEFAULT: '#FFB703',
                        dark: '#FB8500'
                    },
                    accent: {
                        success: '#10b981',
                        warning: '#f59e0b',
                        danger: '#ef4444',
                        info: '#3b82f6'
                    }
                },
                fontFamily: {
                    sans: ['Inter', 'system-ui', 'sans-serif'],
                    display: ['Poppins', 'sans-serif']
                }
            }
        }
    }
</script>
```

## 🎯 Common Utility Classes

### Spacing
```
p-6        → padding: 1.5rem
space-y-6  → margin-top: 1.5rem (for children)
gap-6      → gap: 1.5rem (in grid/flex)
```

### Colors
```
bg-primary           → Background: #006D77
text-primary         → Text: #006D77
hover:bg-primary-dark → Hover background: #00565D
```

### Responsive
```
grid-cols-1          → 1 column (mobile)
md:grid-cols-2       → 2 columns (tablet ≥768px)
lg:grid-cols-4       → 4 columns (desktop ≥1024px)
md:ml-64             → Margin-left for sidebar offset
```

### Shadows & Borders
```
shadow-sm            → Small shadow
shadow-lg            → Large shadow
border border-gray-100 → Light border
rounded-xl           → Extra large border radius
```

## 🏗️ Layout Structure

```
┌─────────────────────────────────────┐
│  Sidebar (fixed, 256px)             │
│  ┌─────────────────────────────┐   │
│  │  Logo                        │   │
│  ├─────────────────────────────┤   │
│  │  Navigation Links            │   │
│  │  - Dashboard                 │   │
│  │  - Properties                │   │
│  │  - Units                     │   │
│  │  - etc.                      │   │
│  ├─────────────────────────────┤   │
│  │  Profile Dropdown            │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────┐
│  Main Content (md:ml-64)            │
│  ┌─────────────────────────────┐   │
│  │  Page Header                 │   │
│  ├─────────────────────────────┤   │
│  │  Statistics Cards            │   │
│  │  ┌───┐ ┌───┐ ┌───┐ ┌───┐  │   │
│  │  │   │ │   │ │   │ │   │  │   │
│  │  └───┘ └───┘ └───┘ └───┘  │   │
│  ├─────────────────────────────┤   │
│  │  Charts & Tables             │   │
│  │                              │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

## 📱 Responsive Breakpoints

```
Mobile:  < 768px   → Sidebar hidden, hamburger visible
Tablet:  ≥ 768px   → Sidebar visible, 2-column grids
Desktop: ≥ 1024px  → Full layout, 4-column grids
```

## 🎨 Status Badge Colors

```html
<!-- Success (Green) -->
<span class="bg-green-100 text-green-800 px-2.5 py-0.5 rounded-full text-xs font-medium">
    Completed
</span>

<!-- Warning (Yellow) -->
<span class="bg-yellow-100 text-yellow-800 px-2.5 py-0.5 rounded-full text-xs font-medium">
    Pending
</span>

<!-- Danger (Red) -->
<span class="bg-red-100 text-red-800 px-2.5 py-0.5 rounded-full text-xs font-medium">
    Overdue
</span>

<!-- Info (Blue) -->
<span class="bg-blue-100 text-blue-800 px-2.5 py-0.5 rounded-full text-xs font-medium">
    Active
</span>
```

## 🔧 Quick Fixes

### Issue: Sidebar not responsive
**Fix:** Ensure these classes are on sidebar:
```html
class="transform -translate-x-full md:translate-x-0"
```

### Issue: Charts not rendering
**Fix:** Check Chart.js is loaded before custom scripts:
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<!-- Then your chart code -->
```

### Issue: Colors not working
**Fix:** Verify Tailwind config script is in <head>

### Issue: Mobile menu not closing
**Fix:** Ensure mobileOverlay has onclick:
```html
<div id="mobileOverlay" onclick="toggleMobileMenu()"></div>
```

## 📦 Required CDN Resources

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Poppins:wght@600;700;800&display=swap" rel="stylesheet">

<!-- Chart.js -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
```

## ✅ Testing Checklist

- [ ] Sidebar visible on desktop
- [ ] Sidebar hidden on mobile (shows hamburger)
- [ ] Mobile menu toggles correctly
- [ ] All navigation links work
- [ ] Profile dropdown opens/closes
- [ ] Charts render correctly
- [ ] Tables responsive on mobile
- [ ] Cards stack properly on mobile
- [ ] All colors match theme
- [ ] Hover effects working
- [ ] Flash messages appear/dismiss

## 🚀 Deployment Notes

1. **For Production:**
   - Consider using Tailwind CLI for custom build
   - Minify CSS/JS
   - Optimize images
   - Enable caching

2. **Browser Support:**
   - Chrome (latest)
   - Firefox (latest)
   - Safari (latest)
   - Edge (latest)

3. **Performance:**
   - Lazy load charts
   - Use CSS transforms for animations
   - Minimize DOM manipulation

---

**Need Help?** Refer to the full CUSTOMIZATION_GUIDE.md for detailed explanations.

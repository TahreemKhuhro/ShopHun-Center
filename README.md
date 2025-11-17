<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopHub Central - All your favorite stores in one place</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Lucide icons for social media placeholders and search -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Custom Tailwind Configuration and Base Styles */
        :root {
            --primary-color: #3b82f6; /* Tailwind blue-500 */
            --primary-hover: #2563eb; /* Tailwind blue-600 */
        }

        /* Use Poppins from Google Fonts */
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

        /* Apply Poppins to the whole body */
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f9fafb; /* Light gray background */
        }

        /* Custom Card Hover Effect */
        .store-card {
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
        }
        .store-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
        }

        /* Search input focus style */
        .search-input:focus {
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.5);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- A. Header Section -->
    <header class="bg-white shadow-md sticky top-0 z-10">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col sm:flex-row justify-between items-center">
            <!-- Website Name and Tagline -->
            <div class="text-center sm:text-left mb-2 sm:mb-0">
                <h1 class="text-3xl font-bold text-gray-800">ShopHub Central</h1>
                <p class="text-sm text-gray-500">All your favorite stores in one place</p>
            </div>
            
            <!-- Simple Navigation (Placeholder structure) -->
            <nav class="space-x-4 text-sm font-medium hidden md:block">
                <a href="#" class="text-gray-600 hover:text-blue-500 transition duration-150">Home</a>
                <a href="#directory" class="text-gray-600 hover:text-blue-500 transition duration-150">Stores</a>
                <a href="#" class="text-gray-600 hover:text-blue-500 transition duration-150">About</a>
            </nav>
        </div>
    </header>

    <!-- B. Main Section: Shopping Platforms Directory -->
    <main class="flex-grow container mx-auto px-4 sm:px-6 lg:px-8 py-12" id="directory">
        <!-- Search Feature C -->
        <div class="mb-10 max-w-xl mx-auto">
            <label for="search-input" class="sr-only">Search Platforms</label>
            <div class="relative">
                <div class="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                    <!-- Lucide Search Icon -->
                    <i data-lucide="search" class="w-5 h-5 text-gray-400"></i>
                </div>
                <input type="text" id="search-input" placeholder="Quickly filter platforms by name..."
                       class="search-input block w-full rounded-full border-gray-300 pl-10 pr-4 py-3 text-base text-gray-900 placeholder-gray-500 border-2 transition duration-200 focus:outline-none"
                       onkeyup="filterPlatforms()" />
            </div>
        </div>

        <!-- Platforms Grid -->
        <div id="platforms-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-6">
            <!-- Platform Cards will be injected here by JavaScript -->
        </div>
    </main>

    <!-- Footer Section -->
    <footer class="bg-gray-800 text-white mt-12">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col md:flex-row justify-between items-center">
            
            <!-- Copyright -->
            <p class="text-sm mb-4 md:mb-0">
                &copy; 2025 ShopHub Central — All rights reserved.
            </p>

            <!-- Social Media Icons (Placeholders using Lucide) -->
            <div class="flex space-x-4">
                <a href="#" aria-label="Twitter" class="text-gray-400 hover:text-blue-400 transition duration-150">
                    <i data-lucide="twitter" class="w-6 h-6"></i>
                </a>
                <a href="#" aria-label="Instagram" class="text-gray-400 hover:text-blue-400 transition duration-150">
                    <i data-lucide="instagram" class="w-6 h-6"></i>
                </a>
                <a href="#" aria-label="Facebook" class="text-gray-400 hover:text-blue-400 transition duration-150">
                    <i data-lucide="facebook" class="w-6 h-6"></i>
                </a>
            </div>
        </div>
    </footer>

    <!-- JavaScript for Data Management and Interactivity -->
    <script>
        // Data structure for all shopping platforms
        const platforms = [
            // Now using placeholder images that simulate logos for a visual look
            { name: "Daraz", url: "https://www.daraz.pk", imageUrl: "https://placehold.co/64x64/f85606/ffffff?text=D", fallbackText: "D" },
            { name: "Amazon", url: "https://www.amazon.com", imageUrl: "https://placehold.co/64x64/ff9900/000000?text=A", fallbackText: "A" },
            { name: "Alibaba", url: "https://www.alibaba.com", imageUrl: "https://placehold.co/64x64/ff6a00/ffffff?text=B", fallbackText: "B" },
            { name: "AliExpress", url: "https://www.aliexpress.com", imageUrl: "https://placehold.co/64x64/e9452b/ffffff?text=AE", fallbackText: "AE" },
            { name: "Temu", url: "https://www.temu.com", imageUrl: "https://placehold.co/64x64/475569/ffffff?text=T", fallbackText: "T" },
            { name: "eBay", url: "https://www.ebay.com", imageUrl: "https://placehold.co/64x64/e53238/ffffff?text=E", fallbackText: "E" },
            { name: "Walmart", url: "https://www.walmart.com", imageUrl: "https://placehold.co/64x64/007dc6/ffffff?text=W", fallbackText: "W" },
            { name: "Shein", url: "https://www.shein.com", imageUrl: "https://placehold.co/64x64/000000/ffffff?text=S", fallbackText: "S" },
            { name: "Flipkart", url: "https://www.flipkart.com", imageUrl: "https://placehold.co/64x64/2874f0/ffffff?text=F", fallbackText: "F" },
            { name: "Etsy", url: "https://www.etsy.com", imageUrl: "https://placehold.co/64x64/f1641e/ffffff?text=E", fallbackText: "E" },
        ];

        const grid = document.getElementById('platforms-grid');
        const searchInput = document.getElementById('search-input');

        /**
         * Generates the HTML card for a single platform.
         * @param {Object} platform - The platform data object.
         * @returns {string} The HTML string for the card.
         */
        function createPlatformCard(platform) {
            return `
                <div data-name="${platform.name.toLowerCase()}" class="store-card bg-white p-6 rounded-xl shadow-lg hover:shadow-xl flex flex-col items-center text-center border border-gray-100">
                    <!-- Platform Logo Image -->
                    <img src="${platform.imageUrl}" alt="${platform.name} Logo" 
                         class="w-16 h-16 rounded-full object-cover mb-4 shadow-md"
                         onerror="this.onerror=null; this.alt='${platform.fallbackText}'; this.style.backgroundColor=platform.color; this.src='data:image/svg+xml,%3Csvg xmlns=\'http://www.w3.org/2000/svg\' width=\'64\' height=\'64\' viewBox=\'0 0 64 64\'%3E%3Crect width=\'64\' height=\'64\' fill=\'#ccc\' rx=\'32\'/%3E%3Ctext x=\'32\' y=\'38\' font-family=\'Arial\' font-size=\'24\' fill=\'#333\' text-anchor=\'middle\'\
                         %3E${platform.fallbackText}%3C/text%3E%3C/svg%3E';">
                    
                    <!-- Platform Name -->
                    <h3 class="text-lg font-semibold text-gray-800 mb-4">${platform.name}</h3>
                    
                    <!-- Visit Store Button -->
                    <a href="${platform.url}" target="_blank" rel="noopener noreferrer"
                       class="w-full py-2 px-4 bg-blue-500 text-white font-medium rounded-lg 
                              hover:bg-blue-600 transition duration-150 ease-in-out transform hover:scale-[1.03] shadow-md">
                        Visit Store
                    </a>
                </div>
            `;
        }

        /**
         * Renders the platform cards to the grid container.
         * @param {Array} filteredPlatforms - List of platforms to render.
         */
        function renderPlatforms(filteredPlatforms) {
            grid.innerHTML = filteredPlatforms.map(createPlatformCard).join('');
            // Re-render Lucide icons after content is updated
            lucide.createIcons();
        }

        /**
         * Filters the platform cards based on the search input value.
         */
        function filterPlatforms() {
            const query = searchInput.value.toLowerCase().trim();
            
            // Filter the main platforms array
            const filtered = platforms.filter(platform => 
                platform.name.toLowerCase().includes(query)
            );

            // Re-render the grid with only the filtered platforms
            renderPlatforms(filtered);

            // Optional: If no results, show a message
            if (filtered.length === 0 && query !== '') {
                grid.innerHTML = `
                    <p class="col-span-full text-center text-gray-500 py-8">
                        No shopping platforms match "${query}". Try a different name.
                    </p>
                `;
            }
        }

        // Initial render when the script loads
        document.addEventListener('DOMContentLoaded', () => {
            renderPlatforms(platforms);
            
            // This is needed to ensure Lucide icons (in the header/footer) are created after the DOM is fully loaded.
            lucide.createIcons(); 
        });

    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bread & Bloom - Artisan Bakery Menu</title>
    <meta name="description" content="Order delicious artisan bread from Bread & Bloom. Choose from our range of low, medium, and high-priced quality bread with customer reviews.">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: "#8B4513",
                        secondary: "#D2B48C",
                        accent: "#A52A2A",
                        light: "#FFF8DC"
                    }
                }
            }
        }
    </script>
</head>
<body class="min-h-screen bg-light font-sans">
    <!-- Header -->
    <header class="bg-primary text-white shadow-lg">
        <div class="container mx-auto px-4 py-4">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="flex items-center mb-4 md:mb-0">
                    <h1 class="text-2xl md:text-3xl font-bold">Bread & Bloom</h1>
                    <span class="ml-2 text-secondary text-xl">🍞</span>
                </div>
                
                <nav class="flex space-x-6">
                    <a href="#" class="hover:text-secondary transition-colors" onclick="event.preventDefault(); scrollToSection('menu')">Menu</a>
                    <a href="#" class="hover:text-secondary transition-colors" onclick="event.preventDefault(); scrollToSection('about')">About</a>
                    <a href="#" class="hover:text-secondary transition-colors" onclick="event.preventDefault(); scrollToSection('contact')">Contact</a>
                </nav>
                
                <div class="mt-4 md:mt-0 flex items-center">
                    <div class="relative">
                        <i class="fas fa-shopping-cart text-2xl"></i>
                        <span id="cart-count" class="absolute -top-2 -right-2 bg-accent text-white rounded-full w-5 h-5 flex items-center justify-center text-xs">0</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="bg-secondary py-12">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl md:text-4xl font-bold text-primary mb-4">Artisan Bread for Every Budget</h2>
            <p class="text-lg md:text-xl text-gray-700 mb-8">From simple loaves to gourmet specialties, we bake with passion and quality ingredients</p>
            <button onclick="scrollToSection('menu')" class="bg-primary text-white px-6 py-3 rounded-lg hover:bg-opacity-90 transition-colors">
                Browse Our Breads
            </button>
        </div>
    </section>

    <!-- Menu Section -->
    <main id="menu" class="container mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold text-center text-primary mb-8">Our Bread Selection</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Bread items will be dynamically generated -->
        </div>
    </main>

    <!-- About Section -->
    <section id="about" class="bg-white py-12">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-primary mb-8">About Bread & Bloom</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                <div>
                    <img src="https://picsum.photos/500/350?random=10" alt="Bakery interior with fresh bread" class="rounded-lg shadow-lg w-full" loading="lazy">
                </div>
                <div>
                    <p class="text-lg text-gray-700 mb-4">
                        At Bread & Bloom, we believe everyone deserves access to quality bread. That's why we offer a range of options from affordable everyday loaves to premium artisan creations.
                    </p>
                    <p class="text-lg text-gray-700">
                        All our bread is baked fresh daily using traditional methods and the finest ingredients. We take pride in our craft and are committed to sustainable baking practices.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="bg-light py-12">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-primary mb-8">Contact Us</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div>
                    <h3 class="text-xl font-semibold mb-4">Visit Our Bakery</h3>
                    <p class="text-gray-700 mb-2">123 Baker Street</p>
                    <p class="text-gray-700 mb-2">Breadville, BR 12345</p>
                    <p class="text-gray-700 mb-4">Open: Mon-Sat 7am-7pm</p>
                    <p class="text-gray-700">Phone: (555) 123-BREAD</p>
                    <p class="text-gray-700">Email: hello@breadandbloom.com</p>
                </div>
                <div>
                    <h3 class="text-xl font-semibold mb-4">Quick Questions?</h3>
                    <form class="space-y-4">
                        <input type="text" placeholder="Your Name" class="w-full px-4 py-2 border border-gray-300 rounded-lg">
                        <input type="email" placeholder="Your Email" class="w-full px-4 py-2 border border-gray-300 rounded-lg">
                        <textarea placeholder="Your Message" rows="4" class="w-full px-4 py-2 border border-gray-300 rounded-lg"></textarea>
                        <button type="submit" class="bg-primary text-white px-6 py-2 rounded-lg hover:bg-opacity-90 transition-colors">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-primary text-white py-8">
        <div class="container mx-auto px-4 text-center">
            <p>&copy; 2023 Bread & Bloom. All rights reserved.</p>
            <div class="mt-4 flex justify-center space-x-4">
                <a href="#" class="hover:text-secondary transition-colors"><i class="fab fa-facebook"></i></a>
                <a href="#" class="hover:text-secondary transition-colors"><i class="fab fa-instagram"></i></a>
                <a href="#" class="hover:text-secondary transition-colors"><i class="fab fa-twitter"></i></a>
            </div>
        </div>
    </footer>

    <!-- Review Modal -->
    <div id="review-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center hidden z-50">
        <div class="bg-white rounded-lg p-6 w-full max-w-md mx-4">
            <h3 class="text-xl font-semibold mb-4">Rate Your Bread</h3>
            <div class="flex mb-4" id="star-rating">
                <i class="far fa-star text-2xl text-gray-300 cursor-pointer mr-1" data-rating="1"></i>
                <i class="far fa-star text-2xl text-gray-300 cursor-pointer mr-1" data-rating="2"></i>
                <i class="far fa-star text-2xl text-gray-300 cursor-pointer mr-1" data-rating="3"></i>
                <i class="far fa-star text-2xl text-gray-300 cursor-pointer mr-1" data-rating="4"></i>
                <i class="far fa-star text-2xl text-gray-300 cursor-pointer mr-1" data-rating="5"></i>
            </div>
            <textarea placeholder="Share your experience..." rows="4" class="w-full px-4 py-2 border border-gray-300 rounded-lg mb-4"></textarea>
            <div class="flex justify-end space-x-4">
                <button onclick="closeReviewModal()" class="px-4 py-2 text-gray-600 rounded-lg">Cancel</button>
                <button onclick="submitReview()" class="bg-primary text-white px-4 py-2 rounded-lg hover:bg-opacity-90">Submit Review</button>
            </div>
        </div>
    </div>

    <script>
        // Bread data
        const breadItems = [
            {
                id: 1,
                name: "Classic White Loaf",
                description: "Our signature soft white bread, perfect for sandwiches and toast",
                price: 4.99,
                category: "low",
                image: "https://picsum.photos/300/200?random=1",
                rating: 4.5,
                reviews: []
            },
            {
                id: 2,
                name: "Whole Wheat Bread",
                description: "Nutritious and hearty whole wheat bread with a soft texture",
                price: 5.49,
                category: "low",
                image: "https://picsum.photos/300/200?random=2",
                rating: 4.2,
                reviews: []
            },
            {
                id: 3,
                name: "French Baguette",
                description: "Crispy crust with a soft interior, authentic French style",
                price: 6.99,
                category: "medium",
                image: "https://picsum.photos/300/200?random=3",
                rating: 4.7,
                reviews: []
            },
            {
                id: 4,
                name: "Sourdough Boule",
                description: "Tangy flavor with a chewy crust, naturally fermented",
                price: 8.99,
                category: "medium",
                image: "https://picsum.photos/300/200?random=4",
                rating: 4.8,
                reviews: []
            },
            {
                id: 5,
                name: "Multigrain Artisan",
                description: "Loaded with seeds and grains for texture and flavor",
                price: 9.99,
                category: "medium",
                image: "https://picsum.photos/300/200?random=5",
                rating: 4.6,
                reviews: []
            },
            {
                id: 6,
                name: "Rosemary Olive Oil",
                description: "Infused with fresh rosemary and premium olive oil",
                price: 12.99,
                category: "high",
                image: "https://picsum.photos/300/200?random=6",
                rating: 4.9,
                reviews: []
            },
            {
                id: 7,
                name: "Walnut Cranberry",
                description: "Sweet and savory combination with walnuts and dried cranberries",
                price: 14.99,
                category: "high",
                image: "https://picsum.photos/300/200?random=7",
                rating: 4.7,
                reviews: []
            },
            {
                id: 8,
                name: "Ancient Grain Loaf",
                description: "Made with spelt, kamut, and einkorn heritage grains",
                price: 16.99,
                category: "high",
                image: "https://picsum.photos/300/200?random=8",
                rating: 4.8,
                reviews: []
            }
        ];

        let cart = [];
        let currentBreadId = null;

        // Initialize the page
        document.addEventListener('DOMContentLoaded', function() {
            renderBreadItems();
            setupEventListeners();
        });

        // Render bread items
        function renderBreadItems() {
            const menuContainer = document.querySelector('#menu .grid');
            menuContainer.innerHTML = '';
            
            breadItems.forEach(bread => {
                const priceClass = getPriceClass(bread.category);
                
                const breadElement = document.createElement('div');
                breadElement.className = 'bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition-shadow';
                breadElement.innerHTML = `
                    <img src="${bread.image}" alt="${bread.name}" class="w-full h-48 object-cover" loading="lazy">
                    <div class="p-4">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-primary">${bread.name}</h3>
                            <span class="${priceClass} px-2 py-1 rounded text-sm font-medium">${bread.category.toUpperCase()}</span>
                        </div>
                        <p class="text-gray-600 mb-4">${bread.description}</p>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-2xl font-bold text-accent">$${bread.price.toFixed(2)}</span>
                            <div class="flex items-center">
                                ${renderStars(bread.rating)}
                                <span class="ml-1 text-sm text-gray-600">(${bread.reviews.length})</span>
                            </div>
                        </div>
                        <div class="flex space-x-2">
                            <button onclick="addToCart(${bread.id})" class="flex-1 bg-primary text-white py-2 rounded-lg hover:bg-opacity-90 transition-colors">
                                Add to Cart
                            </button>
                            <button onclick="openReviewModal(${bread.id})" class="px-4 py-2 border border-primary text-primary rounded-lg hover:bg-primary hover:text-white transition-colors">
                                <i class="fas fa-star"></i>
                            </button>
                        </div>
                    </div>
                `;
                
                menuContainer.appendChild(breadElement);
            });
        }

        // Get price category class
        function getPriceClass(category) {
            switch(category) {
                case 'low': return 'bg-green-100 text-green-800';
                case 'medium': return 'bg-yellow-100 text-yellow-800';
                case 'high': return 'bg-red-100 text-red-800';
                default: return 'bg-gray-100 text-gray-800';
            }
        }

        // Render star rating
        function renderStars(rating) {
            let stars = '';
            const fullStars = Math.floor(rating);
            const hasHalfStar = rating % 1 >= 0.5;
            
            for (let i = 1; i <= 5; i++) {
                if (i <= fullStars) {
                    stars += '<i class="fas fa-star text-yellow-400"></i>';
                } else if (i === fullStars + 1 && hasHalfStar) {
                    stars += '<i class="fas fa-star-half-alt text-yellow-400"></i>';
                } else {
                    stars += '<i class="far fa-star text-yellow-400"></i>';
                }
            }
            
            return stars;
        }

        // Setup event listeners
        function setupEventListeners() {
            // Star rating interaction
            const stars = document.querySelectorAll('#star-rating i');
            stars.forEach(star => {
                star.addEventListener('mouseover', function() {
                    const rating = parseInt(this.getAttribute('data-rating'));
                    highlightStars(rating);
                });
                
                star.addEventListener('click', function() {
                    const rating = parseInt(this.getAttribute('data-rating'));
                    setRating(rating);
                });
            });
            
            document.getElementById('star-rating').addEventListener('mouseleave', resetStars);
        }

        // Cart functionality
        function addToCart(breadId) {
            const bread = breadItems.find(item => item.id === breadId);
            if (bread) {
                cart.push(bread);
                updateCartCount();
                
                // Show added to cart feedback
                const button = event.target;
                const originalText = button.textContent;
                button.textContent = "Added!";
                button.classList.add('bg-green-600');
                
                setTimeout(() => {
                    button.textContent = originalText;
                    button.classList.remove('bg-green-600');
                }, 1500);
            }
        }

        function updateCartCount() {
            document.getElementById('cart-count').textContent = cart.length;
        }

        // Review functionality
        function openReviewModal(breadId) {
            currentBreadId = breadId;
            document.getElementById('review-modal').classList.remove('hidden');
            resetStars();
        }

        function closeReviewModal() {
            document.getElementById('review-modal').classList.add('hidden');
            currentBreadId = null;
            document.querySelector('#review-modal textarea').value = '';
        }

        function highlightStars(rating) {
            const stars = document.querySelectorAll('#star-rating i');
            stars.forEach(star => {
                const starRating = parseInt(star.getAttribute('data-rating'));
                if (starRating <= rating) {
                    star.classList.add('fas', 'text-yellow-400');
                    star.classList.remove('far', 'text-gray-300');
                } else {
                    star.classList.add('far', 'text-gray-300');
                    star.classList.remove('fas', 'text-yellow-400');
                }
            });
        }

        function resetStars() {
            const stars = document.querySelectorAll('#star-rating i');
            stars.forEach(star => {
                star.classList.add('far', 'text-gray-300');
                star.classList.remove('fas', 'text-yellow-400');
            });
        }

        function setRating(rating) {
            highlightStars(rating);
        }

        function submitReview() {
            const stars = document.querySelectorAll('#star-rating i.fas.text-yellow-400');
            const rating = stars.length;
            const comment = document.querySelector('#review-modal textarea').value.trim();
            
            if (rating === 0) {
                alert('Please select a rating');
                return;
            }
            
            const bread = breadItems.find(item => item.id === currentBreadId);
            if (bread) {
                bread.reviews.push({
                    rating: rating,
                    comment: comment,
                    date: new Date().toLocaleDateString()
                });
                
                // Update average rating
                const totalRating = bread.reviews.reduce((sum, review) => sum + review.rating, 0);
                bread.rating = totalRating / bread.reviews.length;
                
                // Re-render bread items to update ratings
                renderBreadItems();
                
                closeReviewModal();
                alert('Thank you for your review!');
            }
        }

        // Utility functions
        function scrollToSection(sectionId) {
            document.getElementById(sectionId).scrollIntoView({ behavior: 'smooth' });
        }
    </script>
</body>
</html>

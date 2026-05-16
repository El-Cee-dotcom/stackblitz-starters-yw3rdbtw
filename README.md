// app/page.tsx
import React from 'react';

// Mock Data for Featured Products
const FEATURED_PRODUCTS = [
  { id: 1, name: "Premium Wireless Headphones", price: 299.99, image: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500" },
  { id: 2, name: "Minimalist Smart Watch", price: 199.99, image: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" },
  { id: 3, name: "Ergonomic Office Chair", price: 349.99, image: "https://images.unsplash.com/photo-1505797149-43b0069ec26b?w=500" },
];

export default function HomePage() {
  return (
    <div className="min-h-screen bg-gray-50">
      {/* 🏠 HERO BANNER */}
      <section className="bg-gradient-to-r from-blue-600 to-indigo-700 text-white py-20 px-6 text-center">
        <div className="max-w-3xl mx-auto">
          <h1 className="text-4xl md:text-6xl font-extrabold mb-4">Upgrade Your Tech, Elevate Your Life</h1>
          <p className="text-lg md:text-xl mb-8 text-blue-100">Exclusive 20% off on all featured arrivals this week only.</p>
          <button className="bg-white text-blue-700 font-semibold px-8 py-3 rounded-full shadow-lg hover:bg-gray-100 transition">
            Shop Current Deals
          </button>
        </div>
      </section>

      {/* 🏷️ FEATURED PRODUCTS */}
      <main className="max-w-7xl mx-auto py-16 px-6">
        <h2 className="text-3xl font-bold text-gray-900 mb-8">Featured Products</h2>
        
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
          {FEATURED_PRODUCTS.map((product) => (
            <div key={product.id} className="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-xl transition flex flex-col">
              <img src={product.image} alt={product.name} className="h-64 w-full object-cover" />
              <div className="p-6 flex flex-col flex-grow">
                <h3 className="text-lg font-semibold text-gray-900 mb-2">{product.name}</h3>
                <p className="text-xl font-bold text-indigo-600 mb-4">${product.price.toFixed(2)}</p>
                <button className="mt-auto w-full bg-indigo-600 text-white py-2.5 rounded-lg font-medium hover:bg-indigo-700 transition">
                  Add to Cart
                </button>
              </div>
            </div>
          ))}
        </div>
      </main>
    </div>
  );
}

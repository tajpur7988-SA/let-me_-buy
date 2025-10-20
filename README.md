


🛍️ Product Display Features
- Product grid layout with image, title, price, and description
- “Add to Cart” button (non-functional for now)
- Responsive design so it looks good on mobile
- Basic styling to make it clean and modern

💡 Updated HTML Snippet (Add inside <section>)
<h2>Our Products</h2>
<div class="product-grid">
  <div class="product-card">
    <img src="https://via.placeholder.com/200" alt="Product 1" />
    <h3>Product Name 1</h3>
    <p class="price">$29.99</p>
    <p>Short description of the product goes here.</p>
    <button>Add to Cart</button>
  </div>
  <div class="product-card">
    <img src="https://via.placeholder.com/200" alt="Product 2" />
    <h3>Product Name 2</h3>
    <p class="price">$49.99</p>
    <p>Short description of the product goes here.</p>
    <button>Add to Cart</button>
  </div>
  <!-- Add more product cards as needed -->
</div>



🎨 Add to <style> for Layout & Styling
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.product-card {
  background: white;
  padding: 15px;
  border-radius: 8px;
  text-align: center;

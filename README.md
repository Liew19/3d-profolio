# 3D Product Portfolio

An interactive 3D product showcase built with React, Three.js, and React Three Fiber. Features 360° rotation controls, animated transitions, and a creative artistic design.

## Features

- 🎨 **Creative Artistic Design**: Glassmorphism UI with smooth animations
- 🔄 **360° Rotation Controls**: Interactive product rotation with speed controls
- 🎮 **Intuitive Navigation**: Product selection and detailed information display
- 📱 **Responsive Design**: Works on desktop and mobile devices
- ⚡ **Performance Optimized**: Efficient 3D rendering with React Three Fiber
- 🎭 **Animated Transitions**: Smooth UI animations with Framer Motion

## Technologies Used

- **React** - Frontend framework
- **Vite** - Build tool and dev server
- **Three.js** - 3D graphics library
- **React Three Fiber** - React reconciler for Three.js
- **@react-three/drei** - Useful helpers for R3F
- **Framer Motion** - Animation library
- **Tailwind CSS** - Styling framework
- **Zustand** - State management (ready for implementation)

## Installation

1. Navigate to the project directory:
   ```bash
   cd 3d-portfolio
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit `http://localhost:5173`

## Project Structure

```
3d-portfolio/
├── src/
│   ├── components/           # React components
│   │   ├── ProductShowcase/  # 3D product display
│   │   ├── UI/              # User interface components
│   │   └── LoadingSpinner/  # Loading animations
│   ├── data/                # Product data and configurations
│   ├── store/               # State management (Zustand)
│   └── assets/              # Images and 3D models
├── public/                  # Static assets
└── styles/                  # Global styles
```

## Usage

1. **Product Selection**: Use the sidebar to select different products
2. **3D Interaction**: 
   - Left click + drag to rotate the view
   - Right click + drag to pan
   - Scroll to zoom in/out
3. **Rotation Controls**:
   - Toggle automatic rotation with the button
   - Adjust rotation speed with the slider
4. **Product Information**: View detailed specs and features for each product

## Customization

### Adding New Products

Edit `src/data/productData.ts` to add new products:

```typescript
{
  id: 'product-6',
  name: 'Your Product Name',
  description: 'Product description here',
  category: 'Your Category',
  specifications: {
    material: 'Material description',
    dimensions: 'Dimensions here',
    weight: 'Weight here',
    color: 'Available colors'
  },
  features: [
    'Feature 1',
    'Feature 2',
    // Add more features
  ],
  images: [
    '/assets/products/your-product-1.jpg',
    // Add more image paths
  ]
}
```

### Customizing 3D Models

The `ProductShowcase` component generates 3D models based on product categories. You can customize the models by modifying the `renderProductModel()` function in `src/components/ProductShowcase.tsx`.

### Styling

The project uses Tailwind CSS for styling. You can customize colors, animations, and layouts by modifying:

- `src/index.css` - Global styles and CSS variables
- `src/App.css` - Main application styles
- Component-specific CSS files

## Performance Considerations

- The application uses efficient 3D rendering with React Three Fiber
- Models are procedurally generated to minimize asset loading
- UI animations are optimized for smooth performance
- Responsive design ensures good performance on mobile devices

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## Support

If you encounter any issues or have questions, please open an issue in the repository.
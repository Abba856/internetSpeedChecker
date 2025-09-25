# Internet Speed Checker

A modern, responsive web application that measures your internet connection's download speed, upload speed, ping, and jitter. Built with HTML, CSS, and JavaScript.

## 🚀 Features

- **Speed Testing**: Measures download speed, upload speed, ping, and jitter
- **Modern UI**: Clean, responsive design with dark/light theme support
- **Real-time Progress**: Visual progress bar during testing
- **Test History**: Stores and displays previous test results in a chart
- **Network Information**: Shows IP address, ISP, and location
- **Share & Save**: Options to share and save test results
- **Responsive Design**: Works on all device sizes from mobile to desktop

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with gradients, flexbox, grid, and animations
- **JavaScript**: Core functionality and speed testing simulation
- **Chart.js**: Interactive chart for visualizing test history
- **Font Awesome**: Icons for UI elements
- **Google Fonts**: Inter font for improved typography

## 📱 How It Works

### Speed Test Simulation
The application simulates internet speed testing:
1. **Ping Test**: Measures the response time of your connection
2. **Download Test**: Simulates downloading data at increasing speeds
3. **Upload Test**: Simulates uploading data based on download speed
4. **Results**: Displays metrics and adds them to test history

### UI Components
- **Progress Bar**: Animated gradient bar shows testing progress
- **Metric Cards**: Displays key metrics in an attractive format
- **Theme Toggle**: Switch between light and dark mode
- **Sidebar Navigation**: Easy access to different sections
- **Test History Chart**: Visual representation of previous tests

## 📋 Usage

1. Click the "Start Test" button to begin the speed test
2. Watch the progress bar as the test measures download and upload speeds
3. View your results in the metric cards
4. Use "Share Results" or "Save Results" buttons to manage your data
5. See historical data in the Test History chart

## 🎨 Design Elements

- **Color Scheme**: Modern gradient colors with primary and accent colors
- **Typography**: Clean, readable fonts using Inter
- **Animations**: Smooth transitions and progress animations
- **Cards**: Elevated content areas with subtle shadows
- **Grid Layout**: Responsive grid system for optimal content arrangement
- **Icons**: Font Awesome icons for visual enhancement

## 📱 Responsive Design

The application is fully responsive:
- **Mobile**: Single column layout for smaller screens
- **Tablet**: Adapts to two-column layout where appropriate
- **Desktop**: Multi-column layout for optimal space utilization

## 🌙 Theme Support

- **Light Theme**: Default theme with light backgrounds
- **Dark Theme**: Eye-friendly dark mode for low-light environments
- **Automatic Switching**: Consistent theme across all components

## 🗂️ File Structure

```
internet-speed-checker/
├── index.html          # Main HTML structure
├── style.css           # Modern CSS styling
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## ⚙️ Customization

### CSS Variables

The application uses CSS variables for easy customization:
- `--primary-color`: Main brand color
- `--secondary-color`: Secondary brand color
- `--accent-color`: Accent elements
- `--text-color`: Text color
- `--bg-color`: Background color
- `--card-color`: Card background color
- `--border-radius`: Border radius for rounded elements

### JavaScript Configuration

You can modify the test simulation parameters in `script.js`:
- `ping` and `jitter` range values
- Download/upload speed ranges
- Progress animation timing

## 🔧 Future Enhancements

- Integration with real speed test APIs
- Historical data export functionality
- Detailed network diagnostics
- Multiple server location selection
- Notification when speeds drop below threshold

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 🐛 Issues

If you encounter any issues or have feature requests, please open an issue in the repository.

---

Made with ❤️ for a better internet experience monitoring tool.
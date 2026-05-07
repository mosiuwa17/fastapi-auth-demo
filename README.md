# 📊 Interactive Data Dashboard

An interactive data visualization dashboard built with Streamlit. Upload CSV files or explore sample datasets with dynamic filtering and multiple chart types.

## 🛠️ Tech Stack

- **Python 3.9+**
- **Streamlit** - Interactive web framework
- **Pandas** - Data manipulation
- **Plotly** - Interactive visualizations
- **NumPy** - Numerical computing

## ✨ Features

- Upload CSV or use sample datasets (Sales/Customer)
- Interactive filters (numeric sliders, categorical dropdowns)
- Multiple chart types: Line, Bar, Scatter, Histogram, Box Plot
- Correlation matrix visualization
- Statistical summary of data
- Download filtered data as CSV
- Auto-refresh and caching for performance

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/motlatsi-mosiuoa/data-dashboard
cd data-dashboard

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the dashboard
streamlit run app.py
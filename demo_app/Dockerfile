FROM python:3.12-slim

WORKDIR /demo_app

COPY demo_app/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# Application
COPY src/streamlit_app.py ./src/streamlit_app.py
COPY .streamlit/config.toml ./.streamlit/config.toml

# Demo datasets
COPY data/outputs/open_positions_dev.csv ./data/outputs/open_positions.csv
COPY data/outputs/stock_prices_dev.csv ./data/outputs/stock_prices.csv
COPY data/outputs/profit_by_month_dev.csv ./data/outputs/profit_by_month.csv
COPY data/outputs/profit_by_stock_dev.csv ./data/outputs/profit_by_stock.csv
COPY data/outputs/fmp_earnings-calendar_dev.csv ./data/outputs/fmp_earnings-calendar.csv

EXPOSE 8501

CMD ["streamlit", "run", "src/streamlit_app.py", \
     "--server.port=8501", \
     "--server.address=0.0.0.0", \
     "--server.headless=true"]
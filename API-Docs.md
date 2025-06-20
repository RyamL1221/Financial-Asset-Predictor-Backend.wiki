Welcome to the Financial-Asset-Predictor-Backend wiki! We'll document our API here.

# Endpoints: 

## /get-stock-ticker/{stock_ticker}:

**METHOD:** GET

**BODY REQUEST TYPE:** N/A

**Return:**


| Situation           | Return Value              
|---------------------|----------------------------|
| Retrieves stock ticker information successfully      | {"eps": eps, "ticker": stock_ticker, "macd": macd_values, "rsi": rsi_values, "bollinger_bands": bollinger_band_values, "beta": beta, "ey": ey, "country": profile.get("country"), "name": profile.get("name"), "shareOutstanding": profile.get("shareOutstanding"), "weburl": profile.get("weburl")}            
| Internal error      | {'statusCode': 500, 'error': 'Internal server error'}

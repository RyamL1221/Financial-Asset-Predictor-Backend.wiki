Welcome to the Financial-Asset-Predictor-Backend wiki! We'll document our API here.

# Endpoints: 

## /get-stock-ticker/{stock_ticker}:

**METHOD:** GET

**BODY REQUEST TYPE:** N/A

**Return:**


| Situation           | Return Value              
|---------------------|----------------------------|
| Retrieves stock ticker information successfully      | {'statusCode': 200, body:  
        "ticker": stock_ticker,
        "macd":             macd_values,
        "rsi":              rsi_values,
        "country":          profile.get("country"),
        "name":             profile.get("name"),
        "shareOutstanding": profile.get("shareOutstanding"),
        "weburl":           profile.get("weburl")}             
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

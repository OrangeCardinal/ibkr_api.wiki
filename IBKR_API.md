This page has several snippets for common tasks that you may want to do with this API. 

## Setup
    from ibkr_api.api import IBKR_API
    from ibkr_api.classes.contracts.contract import Contract
    from ibkr_api.classes.stocks.dow30 import Dow30
    from historical_data_types import HistoricalDataType as HDT


## Get all linked accounts (aka 'Family Codes')
    family_codes = ibkr.request_family_codes()
    for code in family_codes:
        desc = "{0} - {1}".format(code['account_id'],code['family_code'])
        print(desc)

## Find All Contracts that Match 'TSLA'
    request_id, contracts = ibkr.request_matching_symbols('TSLA')
    for c in contracts:
        print(c)
        for deriv_sec_type in c.derivative_security_types:
            print(deriv_sec_type)

## Display Account Positions
    position_data = ibkr.request_positions()
    for data in position_data:
        c = data['contract']
        desc = "{0:<10} {1:<10} {2:>20} {3:>30}".format(data['account'], c.local_symbol, data['position'], data['average_cost'])
        print(desc)

## Get the option chains for all Dow 30 Stocks
    dow30 = Dow30()
    for stk in dow.stocks():
        stk = ibkr.request_contract_data(stk)
        option_chain = ibkr.request_option_chain(stk)
        print(option_chain)

## Get the Last Year of Daily Prices for XOM
    dow30 = Dow30()
    # contract = Contract(symbol="XOM", security_type="STK") - Another way to get a contract
    contract = dow30.XOM()
    duration = "1 Y"
    (message_id, request_id, bar_data) = ibkr.request_historical_data(contract, '', duration, "1 day", HDT.TRADES.value, 1, 1, False, [])
    print("XOM Daily Closes")
    for bar in bar_data:
        print("{0}: {1}".format(bar.date, bar.close))
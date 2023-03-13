The Market Identifier Code (MIC) (ISO 10383) is a unique identification code used to identify [securities trading exchanges](https://en.wikipedia.org/wiki/Securities_exchange), regulated and non-regulated trading markets. The MIC is a four alphanumeric character code, and is defined in ISO 10383[[1]](https://en.wikipedia.org/wiki/Market_Identifier_Code#cite_note-1) by the [International Organization for Standardization](https://en.wikipedia.org/wiki/International_Organization_for_Standardization) (ISO).[[2]](https://en.wikipedia.org/wiki/Market_Identifier_Code#cite_note-2) For example, the US [NASDAQ](https://en.wikipedia.org/wiki/NASDAQ) market is identified by MIC code XNAS.

sample here 
https://www.onixs.biz/fix-dictionary/4.4/app_6_c.html

In a blockchain-based MIC, can centralized authority (ISO) be responsibe for assigning MIC?
Yes, it is possible for a centralized authority like the International Organization for Standardization (ISO) to be responsible for assigning MICs in a blockchain-based FIX protocol implementation.

The ISO is responsible for maintaining various standards, including financial instrument codes such as the Market Identifier Code (MIC). The MIC is used to identify trading venues such as exchanges, multilateral trading facilities, and systematic internalizers. ISO 10383 is the international standard that defines the MIC and provides a list of codes for various trading venues.

In a blockchain-based FIX protocol implementation, the ISO could continue to be responsible for maintaining the list of MICs and assigning new codes as needed. This would ensure consistency and standardization across different blockchain-based implementations and make it easier for market participants to identify trading venues across different platforms.

The blockchain-based FIX protocol could then use the ISO-assigned MICs in their messaging system to identify the relevant trading venue for each transaction. This approach would provide a centralized source of authority for assigning MICs while still leveraging the benefits of a decentralized blockchain-based system for processing and verifying transactions.

Why is MIC module needed?
Some of the FIX Message such as Quote and Market Data Request requires MIC as part of the field, this means that users of Re when intending to send Quote or Market Data Request would make use of the MIC module.


The Market Identifier Code (MIC) is a four-letter code used to identify a trading market or exchange. In a blockchain-based implementation, creating a MIC would typically involve defining certain fields to ensure consistency and standardization across the platform. Some possible fields that could be included in creating a MIC on a blockchain are:

Name: A descriptive name for the market or exchange being identified by the MIC.
Location: The geographic location of the market or exchange.
Asset Class: The type of financial instruments being traded on the market or exchange.
Currency: The currency used for trading on the market or exchange.
Regulatory Authority: The regulatory authority responsible for overseeing the market or exchange.
Status: The current status of the market or exchange (e.g. active, inactive, suspended).
Unique Identifier: A unique identifier that is assigned to the market or exchange and used in conjunction with the MIC.
By defining these fields, a standardized approach can be established for creating MICs on a blockchain-based FIX protocol implementation, which can improve interoperability, consistency, and transparency across the platform.

what are the components of MIC module
1. RegisterMIC - for registering MIC details on the blockchain from ISO
2. UpdateMIC - for updating MIC
3. DeleteMIC - for removing MIC
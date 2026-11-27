# B2B_Sales_Order_Management_Dataset
A B2B sales dataset containing over 30,000 order records, covering customers, products, invoices, payments, shipments, and inventory. Designed for data analysis, business intelligence, and interactive Power BI dashboards to identify business trends and support data-driven decisions.
B2B Sales & Order Management Dataset — Data Guide
1. Dataset name
B2B Sales & Order Management Dataset (Expanded 30K Orders)

Suggested project title: B2B Sales & Order Management Analytics: A Multi-Table Business Intelligence Case Study
2. Overview
This Excel workbook is an expanded, multi-table dataset designed for business intelligence, SQL practice, data analysis, and dashboard development. It contains order, customer, product, invoice, payment, shipment, campaign, inventory, sales-target, and supporting reference data.

The workbook contains 30,080 order records across the two annual order sheets:
- ORDERS_2025: 16,365 rows
- ORDERS_2026: 13,715 rows
The workbook also includes detailed order-line, invoice-line, payment, shipment, and customer-related tables. It is suitable for building a relational data model and investigating sales performance, customer behavior, product performance, regional activity, delivery operations, and payment patterns.
Important: The workbook's _README sheet states that rows beyond the original ID ranges are synthetic and were generated to expand the dataset while matching the original distributions. Treat this as a mixed original-and-synthetic analytical dataset, not as a fully verified real-world transaction database.

3. Workbook contents
The workbook has 24 sheets.
Sheet	Rows	Description / main fields
ORDERS_2025	16,365	2025 order header data: order ID, customer, city, region, dates, channel, status, priority, order total, notes and source file
ORDERS_2026	13,715	2026 order header data with similar order fields
dim_order	30,080	Distinct order-ID dimension/list
order_line_items	78,108	Order product lines, quantity, unit price, unit cost, discount percentage and line total
CUST_MASTER	401	Customer master data, segment, address ID, account manager and payment terms
customer_contacts	1,014	Customer contact names, email addresses and primary-contact flag
Address	466	Address IDs, street and city
user_details	400	User ID, credit limit and phone
products	63	Product code, product name, brand, subcategory, unit price, supplier and description
subcategories	18	Product subcategory reference values
cities	20	City-to-region reference table
regions	5	Region reference values
INVOICES	25,499	Invoice header data: invoice ID, order ID, customer, invoice date and amount
invoice_lines	66,215	Invoice product lines and amounts
payments	24,339	Payment ID, invoice ID, customer, payment date and amount
shipments	31,875	Shipment ID, order ID, shipping mode, ship date and delivery date
Sheet1	31,875	A second shipment table; the _README sheet identifies it as a duplicate of shipments
inventory	24	Product inventory quantities by month for 2025
CAMPAIGN_LOG	140	Campaign name, channel, campaign dates, budget, impressions, clicks and spend
campaign_skus	6	Campaign-to-promoted-SKU mapping
sales_targets	20	Revenue targets by period
exchange_rates	12	Currency exchange-rate reference values and dates
security	5	User email and assigned region
_README	7	Dataset provenance, generation notes and known data-quality issues


Row counts are the number of data rows read from each worksheet, excluding the header row.
4. Main analysis areas
The workbook can support the following analysis:
1. Sales performance
   - Order volume and order value by month, year, region and channel
   - Revenue trends and comparisons between 2025 and 2026
   - Order status and priority analysis
   - Actual revenue compared with available sales targets
2. Customer analysis
   - Customer sales contribution and order frequency
   - Customer segmentation
   - Customer location and regional distribution
   - Account-manager and payment-term analysis
3. Product analysis
   - Product and subcategory performance
   - Quantity sold and sales value
   - Unit price, unit cost and discount analysis
   - Products appearing in order lines but not in the product catalogue
4. Regional analysis
   - Orders and sales by region and customer city
   - Ship-to and bill-to location comparisons
   - Regional performance comparisons
5. Delivery and shipment analysis
   - Shipping mode distribution
   - Time between order and shipment
   - Delivery duration where delivery dates are available
   - Orders with missing delivery dates
   - Potential duplicate or near-duplicate shipment records
6. Invoice and payment analysis
   - Invoice values by customer and period
   - Payments against invoices
   - Unpaid or partially paid invoices
   - Invoices with multiple payment records
7. Campaign analysis
   - Campaign spend, impressions and clicks
   - Click-through rate (CTR)
   - Campaign activity by channel and date
   - Promoted SKU analysis where mappings are available
8. Inventory and target analysis
   - Monthly inventory patterns for 2025
   - Revenue compared with recorded monthly targets
   - Potential stock and sales planning questions
5. Suggested table relationships
Use the following fields as likely relationship keys when building a SQL or Power BI model. Validate uniqueness and referential integrity before creating relationships.
From table	Field	To table	Field
ORDERS_2025 + ORDERS_2026	OrderID	order_line_items	OrderID
ORDERS_2025 + ORDERS_2026	OrderID	INVOICES	OrderID
ORDERS_2025 + ORDERS_2026	OrderID	shipments	OrderID
CUST_MASTER	AddressID	Address	AddressID
CUST_MASTER	CustomerID	customer_contacts	CustomerID
INVOICES	InvoiceID	invoice_lines	InvoiceID
INVOICES	InvoiceID	payments	InvoiceID
products	ProductName	order_line_items	ProductName
products	ProductName	inventory	ProductName
cities	CityName	Order city fields	CustomerCity / ShipToCity / BillToCity
regions	RegionName	cities	RegionName


The order sheets have different schemas: ORDERS_2025 includes LegacyRef and SourceFile, while ORDERS_2026 does not. Append them into a consolidated order table after aligning their common columns. Preserve the year/source information in a new field if useful.

dim_order contains order IDs only. It may be useful as an order dimension, but it does not replace the descriptive fields in the two order sheets.
6. Important data-quality notes
The _README worksheet explicitly documents the following issues. They are intentional characteristics of the supplied dataset and should be assessed rather than silently corrected.
- Synthetic expansion: Rows beyond the original ID ranges were generated. The sheet records the original ranges and generated records.
- Discount calculation inconsistency: LineTotal ignores DiscountPct. Recalculate a net line value only if the project methodology explicitly requires it, and retain the original value for comparison.
- Off-catalog prices: Approximately 9% of order lines have unit prices that differ from catalogue prices.
- Retired or unmatched SKUs: Approximately 1.5% of order lines use SKUs that are not present in products.
- Near-duplicate shipments: Approximately 13% are near-duplicate shipments with a one-day difference.
- Missing delivery dates: Some orders marked Shipped have no DeliveryDate.
- Unpaid invoices: Approximately 12% of invoices are unpaid.
- Extra half-payments: Approximately 8.5% of invoices have an additional half payment.
- Duplicate shipment worksheet: Sheet1 duplicates the shipments sheet. Do not append both sheets, as this would double-count shipment rows.
- Test records: The workbook includes TEST ACCOUNT / DO NOT USE rows. Identify and document how these are handled before producing final business KPIs.
The percentages above are the approximate rates stated in the workbook's _README sheet; they have not been independently recalculated in this guide.
7. Recommended preparation workflow
1. Keep an unchanged copy of the original workbook.
2. Load each worksheet into a staging area in Python, SQL or Power Query.
3. Append ORDERS_2025 and ORDERS_2026 into one order-header table, aligning common columns.
4. Exclude the duplicate Sheet1 from the analytical model and use shipments as the shipment table.
5. Profile null values, duplicate keys, data types, date ranges and unmatched foreign keys.
6. Flag test-account records and decide whether to exclude them from headline metrics.
7. Investigate the documented pricing, discount, payment and shipment issues.
8. Create validated dimension and fact tables, or build a Power BI star schema.
9. Record every transformation so that results are reproducible.
10. Validate totals between source tables and dashboards before presenting findings.
8. Suggested analytical model
A practical starting point for a Power BI or SQL model is:
- FactOrders / FactOrderLines: order headers and order-line transactions
- FactInvoices / FactInvoiceLines: invoice headers and invoice details
- FactPayments: payment transactions
- FactShipments: shipment events
- FactCampaigns: campaign activity
- DimCustomer: customer master and relevant customer attributes
- DimProduct: product catalogue and subcategory
- DimDate: calendar table for order, invoice, payment, campaign and shipment dates
- DimGeography: city and region reference data
- DimSalesTarget: monthly target values
Avoid joining multiple one-to-many fact tables directly without understanding the resulting row multiplication. For example, joining order lines, invoices, invoice lines, payments and shipments in one flat query can inflate totals. Aggregate each fact table at its correct grain or use a properly related dimensional model.
9. Tools that can be used
- Excel / Power Query: initial inspection, cleaning and transformation
- Python (pandas): data profiling, cleaning, validation and exploratory analysis
- SQL: relational modelling, joins, aggregation and analytical queries
- Power BI: data model, DAX measures and interactive dashboards
10. Recommended project questions
- Which regions generate the highest order value?
- How does order volume change between 2025 and 2026?
- Which customers contribute the largest share of sales?
- Which products and subcategories have the highest sales and quantities?
- How do discounts relate to order-line value and margin?
- Which shipping modes are associated with longer delivery times?
- How many shipped orders have no recorded delivery date?
- What proportion of invoice value has been paid?
- Which invoices are unpaid, partially paid or overpaid?
- Which campaigns generate the highest click-through rate?
- How does actual revenue compare with the available monthly targets?
- Which data-quality issues have the greatest impact on reported KPIs?
11. Limitations and interpretation
This is an expanded analytical workbook with documented synthetic records and intentionally retained data-quality issues. It is useful for demonstrating data engineering, data cleaning, relational modelling, business analysis and dashboard development. It should not be presented as a fully audited operational dataset or used to make real financial, customer-credit, supplier or inventory decisions.

Some fields and relationships may require validation. In particular, confirm the meaning and units of exchange_rates, the grain of campaign records, the intended relationship between customer IDs and user IDs, and whether order, invoice and payment amounts represent comparable currencies and accounting periods.

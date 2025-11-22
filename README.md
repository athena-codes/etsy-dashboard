# ETSY ORDER DASHBOARD PRO

**Complete Business Intelligence & Automation System for Etsy Sellers**

Version: 1.0  
Price: $77-97  
Build Time: 8-12 hours  
Market: Etsy sellers who want automated order tracking and business analytics

---

## TABLE OF CONTENTS

1. [Product Overview](#product-overview)
2. [Core Features](#core-features)
3. [Technical Architecture](#technical-architecture)
4. [User Workflow](#user-workflow)
5. [Data Structure](#data-structure)
6. [Automation Workflows](#automation-workflows)
7. [Deliverables](#deliverables)
8. [Setup Requirements](#setup-requirements)
9. [Competitive Advantages](#competitive-advantages)
10. [Future Enhancements](#future-enhancements)
11. [Development Roadmap](#development-roadmap)
12. [GitHub Security](#github-security)

---

## PRODUCT OVERVIEW

### What It Does
Automatically tracks all Etsy orders by parsing order confirmation emails, storing data in Google Sheets, calculating profits, and sending daily/weekly/monthly business reports.

### The Problem It Solves
- Etsy sellers waste 5-10 hours/month manually tracking orders
- No clear profit calculations (fees are complex)
- Tax time is a nightmare without organized records
- No way to track customer lifetime value
- Can't identify best-selling products easily
- Miss opportunities with repeat customers

### Our Solution
A complete automated business dashboard that:
- Captures every order automatically via email parsing
- Calculates true profit after ALL Etsy fees
- Tracks customers and identifies repeat buyers
- Provides real-time business analytics
- Generates tax-ready monthly reports
- Sends daily sales summaries to your phone
- Works WITHOUT needing Etsy API approval

### Why It's Better Than Competitors
**$5-20 products offer:**
- Basic order list only
- Manual data entry required
- No profit calculations
- No analytics
- No automation

**Our $77-97 product offers:**
- Zero manual entry (100% automated)
- Complete profit tracking with fee calculations
- Customer relationship management
- Product performance analytics
- Time-based insights (best selling hours/days)
- Tax-ready reports
- Beautiful visual dashboard
- Real-time notifications
- Weekly & monthly insights
- Professional support

---

## CORE FEATURES

### 1. AUTOMATED ORDER CAPTURE
- **How:** Parses Etsy order confirmation emails every 15 minutes
- **Data Extracted:**
  - Order number
  - Order date & time
  - Customer name
  - Customer email address
  - Shipping address (city, state, country)
  - Item name
  - Quantity
  - Item price
  - Shipping price
  - Tax amount
  - Order total
- **Deduplication:** Checks if order already exists before adding
- **Error Handling:** Logs any failed parses for manual review

### 2. PROFIT CALCULATION ENGINE
**Automatically calculates for each order:**

**Etsy Fee Structure (2024):**
- Transaction Fee: 6.5% of item price + shipping
- Payment Processing: 3% + $0.25 per order
- Listing Fee: $0.20 (user configurable per product)
- Offsite Ads Fee: 15% (if applicable - user configurable)

**Profit Formula:**
```
Gross Revenue = Item Price + Shipping
Total Fees = (Gross × 0.065) + (Gross × 0.03 + 0.25) + Listing Fee
Cost of Goods = User Input (optional)
Net Profit = Gross Revenue - Total Fees - Cost of Goods
Profit Margin = (Net Profit / Gross Revenue) × 100
```

### 3. REAL-TIME DASHBOARD
**Google Sheets "Dashboard" tab shows:**

**Today:**
- Total orders
- Total revenue
- Total profit
- Average order value
- Top selling item

**This Week:**
- Orders (with % change vs last week)
- Revenue (with % change)
- Profit (with % change)
- Best selling day
- Peak sales hour

**This Month:**
- Total orders
- Total revenue
- Total profit
- Top 5 products
- Top 5 customers
- Customer count (new vs returning)

**All Time:**
- Total lifetime orders
- Total lifetime revenue
- Total lifetime profit
- Most profitable product
- Best customer

### 4. CUSTOMER RELATIONSHIP MANAGEMENT
**Tracks each customer:**
- Name & email
- Total orders
- Total spent (lifetime value)
- First order date
- Last order date
- Average order value
- Favorite product
- Days since last purchase

**Automated Alerts:**
- Email notification when repeat customer orders
- Identifies VIP customers (3+ orders)
- Flags at-risk customers (haven't ordered in 90 days)

### 5. PRODUCT PERFORMANCE ANALYTICS
**Tracks each product:**
- Total units sold
- Total revenue generated
- Average sale price
- First sold date
- Last sold date
- Sales velocity (units per week)
- Profit margin
- Stock level (user updated manually)

**Automated Insights:**
- Top 10 best sellers (by revenue)
- Top 10 best sellers (by units)
- Top 10 most profitable (by margin)
- Trending products (increasing sales velocity)
- Slow movers (decreasing velocity)

### 6. TIME-BASED ANALYTICS
**Analyzes when sales happen:**
- Best selling day of week
- Worst selling day of week
- Peak selling hour (for posting new listings)
- Slowest hour
- Weekend vs weekday comparison
- Monthly seasonality trends

### 7. AUTOMATED NOTIFICATIONS

**Instant Order Notifications:**
- Sent immediately when new order detected
- Includes: Customer name, item, amount, profit
- SMS option (via email-to-SMS gateways)

**Daily Summary (9 PM):**
- Today's sales count
- Today's revenue
- Today's profit
- Comparison to yesterday
- Comparison to same day last week
- Top selling item today

**Weekly Report (Sunday 8 PM):**
- Week summary
- Week over week growth
- Best selling products
- Top customers
- Insights & recommendations

**Monthly Report (1st of month, 9 AM):**
- Complete month summary
- Revenue & profit breakdown
- Tax-ready report
- Product performance rankings
- Customer analysis
- Growth recommendations

### 8. TAX-READY REPORTS
**Monthly Tax Report includes:**
- Total gross revenue
- Breakdown by product category
- Total Etsy fees paid
- Total shipping collected
- Total sales tax collected
- Net taxable income
- Deductible expenses
- Customer count by state (for nexus tracking)
- Formatted for easy handoff to accountant

---

## TECHNICAL ARCHITECTURE

### Tech Stack
- **n8n Cloud:** Workflow automation platform (free tier: 5,000 executions/month)
- **Google Sheets API:** Data storage & dashboard (free, unlimited)
- **Gmail API:** Email parsing & notifications (free, 100 emails/day limit)
- **JavaScript/Node.js:** Custom code nodes for parsing & calculations

### API Requirements
**Google Cloud Platform:**
- Google Sheets API (enabled)
- Gmail API (enabled)
- OAuth 2.0 credentials (Web Application type)

**n8n:**
- Free Cloud account OR self-hosted instance
- Credentials configured for Google services

**No Etsy API Required:**
- Uses email parsing instead
- Works immediately without approval wait
- Future-proof: can upgrade to Etsy API later with minimal changes

### Data Flow
```
Etsy sends order email
    ↓
Gmail receives email (user's inbox)
    ↓
n8n checks Gmail every 15 min
    ↓
n8n parses email HTML
    ↓
n8n checks if order exists in Sheets
    ↓ (if new)
n8n writes to "Orders" sheet
    ↓
n8n updates "Dashboard" calculations
    ↓
n8n updates "Customers" data
    ↓
n8n updates "Products" data
    ↓
n8n sends instant notification (optional)
```

### Execution Frequency
- **Order Checking:** Every 15 minutes (96 executions/day)
- **Daily Summary:** Once per day at 9 PM (1 execution/day)
- **Weekly Report:** Once per week on Sunday (1 execution/week)
- **Monthly Report:** Once per month on 1st (1 execution/month)

**Total monthly executions:** ~3,000 (well within free tier)

---

## USER WORKFLOW

### Initial Setup (20-30 minutes)
1. User purchases product ($77-97)
2. Downloads package containing:
   - n8n workflow JSON file
   - Google Sheets template (XLSX)
   - Setup guide PDF
   - Video tutorial link
3. Creates Google Cloud project (5 min)
4. Enables APIs (2 min)
5. Creates OAuth credentials (5 min)
6. Creates n8n account (2 min)
7. Imports workflow to n8n (2 min)
8. Adds Google credentials to n8n (5 min)
9. Copies Google Sheets template to their Drive (2 min)
10. Updates workflow with their Sheet ID (2 min)
11. Tests with sample email (3 min)
12. Activates workflow

### Daily Usage (0 minutes - fully automated)
1. Etsy sends order confirmation emails to their Gmail
2. System automatically processes everything
3. User receives daily summary at 9 PM
4. User checks dashboard whenever they want

### Optional Customization
- Adjust notification times
- Add custom product costs for profit tracking
- Set stock levels for inventory alerts
- Customize email templates
- Add additional calculated fields

---

## DATA STRUCTURE

### Google Sheets File: "Etsy Dashboard Pro"

#### SHEET 1: "Orders" (Master Record)
| Column | Data Type | Example | Notes |
|--------|-----------|---------|-------|
| Order Number | Text | 1234567890 | Unique identifier |
| Order Date | Date | 2024-01-15 | Parsed from email |
| Order Time | Time | 14:23:00 | Parsed from email |
| Customer Name | Text | Jane Smith | Full name |
| Customer Email | Email | jane@email.com | For CRM |
| Item Name | Text | Handmade Ceramic Mug | Product title |
| Quantity | Number | 2 | Items ordered |
| Item Price | Currency | $32.00 | Unit price |
| Shipping | Currency | $5.00 | Shipping cost |
| Tax | Currency | $2.96 | Sales tax |
| Order Total | Currency | $37.96 | Total charged |
| Transaction Fee | Currency | $2.47 | 6.5% of total |
| Processing Fee | Currency | $1.39 | 3% + $0.25 |
| Listing Fee | Currency | $0.20 | Per listing |
| Offsite Ads | Currency | $0.00 | If applicable |
| Total Fees | Currency | $4.06 | Sum of all fees |
| COGS | Currency | $8.00 | User input |
| Net Profit | Currency | $25.90 | Revenue - Fees - COGS |
| Profit Margin | Percentage | 68.2% | Calculated |
| City | Text | Boston | Shipping city |
| State | Text | MA | Shipping state |
| Country | Text | USA | Shipping country |
| Status | Dropdown | Completed | Order status |
| Notes | Text | Repeat customer! | User notes |

#### SHEET 2: "Dashboard" (Live Analytics)
**Section A: Today**
- Orders Today (COUNT)
- Revenue Today (SUM)
- Profit Today (SUM)
- Avg Order Value (AVERAGE)
- Top Item Today (MODE)

**Section B: This Week**
- Orders This Week (COUNTIFS with date range)
- Revenue This Week (SUMIFS)
- Profit This Week (SUMIFS)
- % Change vs Last Week (calculated)
- Best Day This Week (analysis)
- Peak Hour This Week (analysis)

**Section C: This Month**
- Orders This Month (COUNTIFS)
- Revenue This Month (SUMIFS)
- Profit This Month (SUMIFS)
- % Change vs Last Month (calculated)
- New Customers (COUNTIFS)
- Repeat Customers (COUNTIFS)
- Top 5 Products (analysis)
- Top 5 Customers (analysis)

**Section D: All Time**
- Total Lifetime Orders (COUNT)
- Total Lifetime Revenue (SUM)
- Total Lifetime Profit (SUM)
- Most Profitable Product (analysis)
- Best Customer (analysis)
- Average Order Value (AVERAGE)

**Section E: Quick Stats**
- Orders per Day (30-day avg)
- Revenue per Day (30-day avg)
- Profit Margin (average %)
- Customer Acquisition Rate
- Repeat Purchase Rate

#### SHEET 3: "Customers" (CRM Database)
| Column | Data Type | Formula/Source |
|--------|-----------|----------------|
| Customer Email | Text | Unique list from Orders |
| Customer Name | Text | From Orders |
| First Order Date | Date | MIN(Orders!Date) |
| Last Order Date | Date | MAX(Orders!Date) |
| Total Orders | Number | COUNTIF |
| Total Spent | Currency | SUMIF |
| Avg Order Value | Currency | Total Spent / Orders |
| Favorite Product | Text | MODE of purchases |
| Days Since Last Order | Number | TODAY() - Last Order |
| Customer Status | Text | New/Active/VIP/At Risk |
| Notes | Text | User input |

#### SHEET 4: "Products" (Inventory Tracking)
| Column | Data Type | Formula/Source |
|--------|-----------|----------------|
| Product Name | Text | Unique list from Orders |
| Total Units Sold | Number | SUMIF(Quantity) |
| Total Revenue | Currency | SUMIF(Revenue) |
| Avg Sale Price | Currency | Revenue / Units |
| First Sold | Date | MIN(Date) |
| Last Sold | Date | MAX(Date) |
| Sales Velocity | Number | Units / Weeks Active |
| Avg Profit Margin | Percentage | Average margin |
| Stock Level | Number | User input |
| Reorder Point | Number | User input |
| Status | Text | Active/Low Stock/Out |
| Notes | Text | User input |

#### SHEET 5: "Monthly Archive"
| Column | Data Type | Source |
|--------|-----------|--------|
| Month | Text | "Jan 2024" |
| Orders | Number | Monthly count |
| Revenue | Currency | Monthly sum |
| Fees | Currency | Monthly sum |
| Profit | Currency | Monthly sum |
| Avg Order Value | Currency | Calculated |
| Top Product | Text | Analysis |
| New Customers | Number | Count |
| Notes | Text | User input |

#### SHEET 6: "Tax Report" (Auto-Generated Monthly)
**Generated on 1st of each month for previous month**

- Report Period
- Total Gross Revenue
- Revenue by Product Category
- Total Etsy Fees Paid
- Total Shipping Collected
- Total Sales Tax Collected
- Net Taxable Income
- Customer Count by State
- Average Order Value
- Total Orders

#### SHEET 7: "Settings" (User Configuration)
| Setting | Value | Notes |
|---------|-------|-------|
| Business Name | Text | For reports |
| Owner Name | Text | For notifications |
| Email for Notifications | Email | Where to send alerts |
| Cost of Goods (Default) | Currency | Per product override |
| Offsite Ads Enabled | Yes/No | 15% fee if yes |
| Low Stock Threshold | Number | Alert trigger |
| At-Risk Customer Days | Number | Days without order |
| Time Zone | Text | For scheduling |
| Currency Symbol | Text | $ or € etc |

---

## AUTOMATION WORKFLOWS

### WORKFLOW 1: Order Processing (Every 15 minutes)

**Trigger:** Schedule (Every 15 minutes)

**Node 1: Gmail - Search Emails**
- Search: `from:transaction@etsy.com subject:"sold" is:unread`
- Returns: All unread Etsy order emails
- Mark as read: Yes (to avoid duplicates)

**Node 2: Code - Parse Email HTML**
```javascript
// Extract order data from email HTML
const items = $input.all();
const parsedOrders = [];

for (const item of items) {
  const emailBody = item.json.body;
  
  // Regex patterns for data extraction
  const orderNum = emailBody.match(/Order #(\d+)/)?.[1];
  const customerName = emailBody.match(/Ship to: ([^<]+)/)?.[1];
  const customerEmail = emailBody.match(/Buyer: ([^\s]+@[^\s]+)/)?.[1];
  const itemName = emailBody.match(/Item: ([^<]+)/)?.[1];
  const quantity = emailBody.match(/Quantity: (\d+)/)?.[1];
  const price = emailBody.match(/Item price: \$([0-9.]+)/)?.[1];
  const shipping = emailBody.match(/Shipping: \$([0-9.]+)/)?.[1];
  const total = emailBody.match(/Order total: \$([0-9.]+)/)?.[1];
  const orderDate = item.json.date;
  
  // Calculate fees
  const grossRevenue = parseFloat(total);
  const transactionFee = grossRevenue * 0.065;
  const processingFee = grossRevenue * 0.03 + 0.25;
  const listingFee = 0.20;
  const totalFees = transactionFee + processingFee + listingFee;
  const netProfit = grossRevenue - totalFees;
  const profitMargin = (netProfit / grossRevenue) * 100;
  
  parsedOrders.push({
    orderNumber: orderNum,
    orderDate: new Date(orderDate).toLocaleDateString(),
    orderTime: new Date(orderDate).toLocaleTimeString(),
    customerName,
    customerEmail,
    itemName,
    quantity: parseInt(quantity),
    itemPrice: parseFloat(price),
    shipping: parseFloat(shipping),
    orderTotal: grossRevenue,
    transactionFee,
    processingFee,
    listingFee,
    totalFees,
    netProfit,
    profitMargin
  });
}

return parsedOrders;
```

**Node 3: Google Sheets - Check if Order Exists**
- Action: Lookup
- Sheet: Orders
- Column: Order Number
- Value: `{{$json.orderNumber}}`

**Node 4: IF - Is New Order?**
- Condition: `{{$node["Google Sheets"].json.found}} === false`

**Node 5: Google Sheets - Append Row (If new)**
- Action: Append
- Sheet: Orders
- Values: All parsed data

**Node 6: Google Sheets - Update Dashboard**
- Trigger formulas recalculation
- Update timestamp

**Node 7: Google Sheets - Update Customers**
- Check if customer exists
- Update or create customer record
- Calculate lifetime value

**Node 8: Google Sheets - Update Products**
- Check if product exists
- Update sales count
- Update revenue

**Node 9: Gmail - Send Instant Notification (Optional)**
- To: User email from Settings sheet
- Subject: `New Etsy Sale! ${{$json.orderTotal}}`
- Body: Beautiful HTML with order details

### WORKFLOW 2: Daily Summary (9 PM Daily)

**Trigger:** Schedule (Daily at 21:00)

**Node 1: Google Sheets - Read Today's Orders**
- Filter: Date = TODAY()
- Return: All columns

**Node 2: Code - Calculate Daily Stats**
```javascript
const orders = $input.all();
const totalOrders = orders.length;
const totalRevenue = orders.reduce((sum, o) => sum + o.json.orderTotal, 0);
const totalProfit = orders.reduce((sum, o) => sum + o.json.netProfit, 0);
const avgOrderValue = totalRevenue / totalOrders;
const topItem = // Calculate mode of itemName

return {
  date: new Date().toLocaleDateString(),
  totalOrders,
  totalRevenue,
  totalProfit,
  avgOrderValue,
  topItem
};
```

**Node 3: Google Sheets - Get Yesterday's Data**
- For comparison

**Node 4: Code - Generate HTML Email**
```javascript
const html = `
<html>
<body style="font-family: Arial; max-width: 600px;">
  <h2>📊 Daily Sales Summary - ${date}</h2>
  
  <div style="background: #f0f0f0; padding: 20px; margin: 20px 0;">
    <h3>Today's Performance</h3>
    <p><strong>Orders:</strong> ${totalOrders}</p>
    <p><strong>Revenue:</strong> $${totalRevenue.toFixed(2)}</p>
    <p><strong>Profit:</strong> $${totalProfit.toFixed(2)}</p>
    <p><strong>Avg Order:</strong> $${avgOrderValue.toFixed(2)}</p>
  </div>
  
  <div style="background: #e8f4f8; padding: 20px; margin: 20px 0;">
    <h3>Comparison to Yesterday</h3>
    <p>Orders: ${changePercent}%</p>
    <p>Revenue: ${revenueChange}%</p>
  </div>
  
  <p><strong>Top Seller Today:</strong> ${topItem}</p>
  
  <a href="[SHEET_LINK]" style="display: inline-block; background: #4CAF50; color: white; padding: 10px 20px; text-decoration: none; margin: 20px 0;">View Full Dashboard</a>
</body>
</html>
`;
return { html };
```

**Node 5: Gmail - Send Daily Summary**
- To: User email
- Subject: `Daily Etsy Sales Summary - ${date}`
- HTML Body: Generated HTML

### WORKFLOW 3: Weekly Report (Sunday 8 PM)

**Trigger:** Schedule (Weekly - Sunday at 20:00)

**Node 1: Google Sheets - Get Last 7 Days**
**Node 2: Google Sheets - Get Previous 7 Days (for comparison)**
**Node 3: Code - Analyze Week**
- Calculate week over week growth
- Find best selling day
- Calculate peak hour
- Identify trending products
**Node 4: Code - Generate Weekly Email**
**Node 5: Gmail - Send Weekly Report**

### WORKFLOW 4: Monthly Report (1st of Month, 9 AM)

**Trigger:** Schedule (Monthly - 1st at 09:00)

**Node 1: Google Sheets - Get Last Month Data**
**Node 2: Code - Generate Tax Report**
**Node 3: Google Sheets - Create Monthly Archive**
**Node 4: Code - Generate Monthly Email with PDF attachment**
**Node 5: Gmail - Send Monthly Report**

---

## DELIVERABLES

### What Customer Receives

**1. n8n Workflow File**
- `etsy-dashboard-pro.json` (clean template with placeholders)
- Fully commented code nodes
- Error handling built-in
- Ready to import

**2. Google Sheets Template**
- `Etsy-Dashboard-Template.xlsx`
- All 7 sheets pre-configured
- Formulas already set up
- Beautiful formatting
- Sample data for testing

**3. Setup Guide PDF**
- 20+ pages with screenshots
- Step-by-step Google Cloud setup
- n8n credential configuration
- Workflow import instructions
- Testing checklist
- Troubleshooting section
- FAQ

**4. Video Tutorial**
- 30-40 minute walkthrough
- Shows every step of setup
- Demonstrates how to use dashboard
- Tips for customization
- Hosted on YouTube (unlisted)

**5. Email Templates**
- HTML templates for notifications
- Customizable branding
- Mobile-responsive design

**6. Support**
- Email support for 30 days
- Response within 24 hours
- Help with setup issues
- Troubleshooting assistance

**7. Lifetime Updates**
- Free workflow updates
- New features added
- Etsy fee structure updates
- Email when updates available

---

## SETUP REQUIREMENTS

### User Must Have

**Accounts (All Free):**
- Google account (for Gmail, Sheets, Cloud Console)
- n8n Cloud account (free tier) OR ability to self-host
- Etsy seller account (obviously)

**Technical Skills:**
- Able to follow step-by-step instructions
- Basic understanding of spreadsheets
- Can copy/paste credentials
- Can import files

**Time Investment:**
- Initial setup: 20-30 minutes
- Learning dashboard: 10 minutes
- Ongoing: 0 minutes (fully automated)

**Costs:**
- This product: $77-97 (one-time)
- n8n Cloud: $0/month (free tier sufficient)
- Google APIs: $0/month (free forever)
- **Total monthly cost: $0**

### What User Does NOT Need

- ❌ Etsy API approval (works without it!)
- ❌ Coding knowledge
- ❌ Paid n8n subscription
- ❌ Web hosting
- ❌ Database setup
- ❌ Monthly subscriptions

---

## COMPETITIVE ADVANTAGES

### vs. $5-20 Basic Trackers
✅ We have automated parsing (they require manual entry)  
✅ We calculate true profit (they don't account for fees)  
✅ We provide analytics (they just list orders)  
✅ We track customers (they don't)  
✅ We send reports (they don't)  
✅ We include support (they don't)  

### vs. $50-100/month SaaS Tools
✅ We're one-time payment (they charge monthly)  
✅ We own the data in our own Google Sheet (they lock you in)  
✅ We're customizable (they're rigid)  
✅ We work forever (they require subscription)  
✅ We include source code (they're black box)  

### vs. Building Custom Solution
✅ We're ready in 30 min (custom = days/weeks)  
✅ We're tested (custom = bugs to fix)  
✅ We include docs (custom = no docs)  
✅ We cost $77-97 (developer costs $500+)  
✅ We include updates (custom = pay for updates)  

---

## FUTURE ENHANCEMENTS

### Version 1.1 (When User Gets Etsy API)
- Direct Etsy API integration
- Auto-update order status
- Inventory sync
- Automatic listing creation

### Version 1.2 (Advanced Analytics)
- Predictive sales forecasting
- Seasonal trend analysis
- Customer churn prediction
- Pricing optimization suggestions
- A/B testing framework

### Version 1.3 (Multi-Platform)
- Shopify integration
- Amazon Handmade integration
- eBay integration
- Unified dashboard

### Version 2.0 (AI-Powered)
- AI-generated product descriptions
- AI photo enhancement
- AI customer service responses
- AI inventory forecasting

---

## DEVELOPMENT ROADMAP

### Phase 1: Core Build (Today - 8 hours)
- [x] Write comprehensive README
- [ ] Create email parsing code (2 hours)
- [ ] Build Google Sheets template (2 hours)
- [ ] Create main workflow (2 hours)
- [ ] Test with sample data (1 hour)
- [ ] Create notification workflows (1 hour)

### Phase 2: Documentation (Tomorrow - 4 hours)
- [ ] Write setup guide PDF (2 hours)
- [ ] Create video tutorial (2 hours)

### Phase 3: Polish (Tomorrow - 2 hours)
- [ ] Test end-to-end with real Etsy email
- [ ] Fix any bugs
- [ ] Finalize all files
- [ ] Create package ZIP

### Phase 4: Launch (Tomorrow - 2 hours)
- [ ] Create Etsy listing
- [ ] Create Gumroad listing
- [ ] Set up GitHub repo (public template)
- [ ] Launch!

**Total Time: 16 hours over 2 days**

---

## GITHUB SECURITY

### The Problem
- n8n workflow JSON contains credential references
- If we hardcode API keys, GitHub will flag them
- Need to share code publicly without exposing secrets

### The Solution

**1. Use n8n Credentials System**
- Store all API keys as n8n credentials
- Workflow references: `{{$credentials.googleSheets}}`
- Never hardcoded in JSON

**2. Clean Template for GitHub**
```
/etsy-dashboard-pro/
  ├── README.md (this file)
  ├── workflow-template.json (clean, no credentials)
  ├── .env.example (shows what credentials needed)
  ├── setup-guide.md
  └── templates/
      └── Etsy-Dashboard-Template.xlsx
```

**3. .gitignore File**
```
# Ignore files with real credentials
*-LIVE.json
*-MY-VERSION.json
.env
credentials.json
google-credentials.json

# Ignore test data
test-emails/
sample-data/
```

**4. Credential Placeholders in JSON**
Instead of:
```json
{
  "credentials": {
    "googleSheetsOAuth2Api": {
      "id": "123",
      "name": "My Google Account"
    }
  }
}
```

We use:
```json
{
  "credentials": {
    "googleSheetsOAuth2Api": {
      "id": "REPLACE_WITH_YOUR_CREDENTIAL_ID",
      "name": "Google Sheets - Replace with yours"
    }
  }
}
```

**5. Setup Instructions in README**
```markdown
## Credentials Setup

1. In n8n, create these credentials:
   - Google Sheets OAuth2
   - Gmail OAuth2

2. Note the credential IDs

3. Find these lines in the workflow:
   - Line 45: "REPLACE_WITH_YOUR_CREDENTIAL_ID"
   - Line 89: "REPLACE_WITH_YOUR_CREDENTIAL_ID"

4. Replace with your actual credential IDs
```

**6. Two Versions We Maintain**
- `workflow-template.json` → GitHub (public, clean)
- `workflow-LIVE.json` → Local only (has real creds, in .gitignore)

---

## SUCCESS METRICS

### For This Product
- **Build Time:** 16 hours total
- **Launch Target:** Within 48 hours from now
- **First Sale Target:** Within 7 days
- **First Month Target:** 20 sales × $77 = $1,540
- **Review Target:** 4.5+ stars average

### For Business Growth
- **Month 1-2:** $1,500-3,000 (Etsy Dashboard only)
- **Month 3-4:** $4,000-8,000 (add Social Media Poster)
- **Month 5-6:** $10,000-15,000 (add Competitor Tracker)
- **Month 7-12:** $15,000-25,000/month (scale with ads)
- **Year 1 Goal:** $100,000+ total revenue

---

## NOTES FOR DEVELOPMENT

### Key Decisions Made
1. ✅ Email parsing instead of Etsy API (faster to market, no approval wait)
2. ✅ Google Sheets instead of database (familiar to users, zero setup)
3. ✅ n8n Cloud instead of self-hosted (easier for users)
4. ✅ One-time payment instead of subscription (higher perceived value)
5. ✅ All-in-one dashboard instead of separate tools (complete solution)

### Technical Constraints
- Gmail API: 100 emails/day send limit (fine for notifications)
- n8n Free: 5,000 executions/month (we use ~3,000)
- Google Sheets: 10 million cells max (will never hit this)
- Execution time: 60 seconds max per workflow run

### Assumptions
- Etsy order emails have consistent format
- User has Gmail (not Yahoo, Outlook, etc.)
- User comfortable with Google Sheets
- User wants automated vs manual tracking
- User willing to spend 30 min on setup

### Risks & Mitigations
**Risk:** Etsy changes email format  
**Mitigation:** Regex patterns are flexible, can update quickly

**Risk:** User can't set up Google Cloud  
**Mitigation:** Extremely detailed guide with screenshots

**Risk:** User exceeds free tier limits  
**Mitigation:** Very unlikely with current execution frequency

**Risk:** Competitor copies our product  
**Mitigation:** Superior documentation, support, continuous updates

---

## APPENDIX

### Etsy Email Format (2024)
```
From: transaction@etsy.com
Subject: You sold [Item Name]!

Order #1234567890
Order date: Jan 15, 2024 at 2:23 PM

Ship to: Jane Smith
123 Main St
Boston, MA 02101

Item: Handmade Ceramic Coffee Mug
Quantity: 2
Item price: $32.00
Shipping: $5.00
Sales tax: $2.96
Order total: $37.96

Buyer: jane@email.com
```

### Google Sheets Formulas Reference

**Count Today's Orders:**
```
=COUNTIF(Orders!B:B, TODAY())
```

**Sum Today's Revenue:**
```
=SUMIF(Orders!B:B, TODAY(), Orders!K:K)
```

**Week Over Week Growth:**
```
=(ThisWeek - LastWeek) / LastWeek * 100
```

**Top Selling Product:**
```
=INDEX(Orders!F:F, MODE(MATCH(Orders!F:F, Orders!F:F, 0)))
```

### Common Troubleshooting

**Issue:** Workflow not triggering  
**Fix:** Check n8n workflow is "Active" (toggle in top right)

**Issue:** No data appearing in Sheets  
**Fix:** Verify Sheet ID in workflow matches your Sheet

**Issue:** Duplicate orders  
**Fix:** Ensure "Mark as read" is enabled in Gmail node

**Issue:** Profit calculations wrong  
**Fix:** Check fee percentages in Settings sheet

**Issue:** Emails not sending  
**Fix:** Verify Gmail OAuth is connected properly

---

**END OF README**

This document serves as the complete specification and reference for building Etsy Order Dashboard Pro.

Last Updated: November 21, 2024  
Version: 1.0  
Author: Athena (with Claude)
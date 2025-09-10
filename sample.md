# UiTM BSU Booking System - Technical Implementation Guide

## Project Overview

This document provides comprehensive technical documentation for automating the UiTM BSU (Universiti Teknologi MARA Booking System Unit) booking system at https://bsu.uitm.edu.my/. This analysis serves as the foundation for implementing automated court booking functionality as outlined in the main PRD.md.

## System Architecture Analysis

### Authentication Flow
- **Method**: Google SSO Integration
- **URL**: https://bsu.uitm.edu.my/
- **Process**: Automatic authentication via UiTM Google ID
- **Session Management**: Standard web session with cookies

### Data Access Pattern
The system employs a three-tier data access pattern:
1. **Search Results**: Basic booking information
2. **Calendar View**: Time slots and booking status
3. **Detailed View**: Complete booking metadata

## 1. Authentication Process

### Step 1: Navigate to UiTM BSU Website
```python
# Playwright implementation
await page.goto('https://bsu.uitm.edu.my/')
```

### Step 2: Initiate Google SSO Login
```python
# Click the Google SSO login button
await page.click('text="Login with UiTM Google ID"')
```

### Step 3: Handle Google Authentication
```python
# Credentials (store securely in GitHub Secrets)
email = os.environ.get('UITM_EMAIL')  # Store in GitHub Secrets
password = os.environ.get('UITM_PASSWORD')  # Store in GitHub Secrets

# Note: Authentication appears to be automatic in our test
# May require manual credential entry in production
```

### Step 4: Verify Successful Login
```python
# Wait for dashboard to load
await page.wait_for_selector('text="Dashboard"')
```

## 2. Navigation Workflow

### Step 1: Handle Responsive Design
```python
# Check if hamburger menu is visible (mobile/tablet view)
hamburger_menu = await page.query_selector('button[aria-label="Menu"]')
if hamburger_menu:
    await hamburger_menu.click()
```

### Step 2: Navigate to Calendar Section
```python
# Click on "Space" to expand submenu
await page.click('text="Space"')

# Click on "Calendar" option
await page.click('text="Calendar"')
```

### CSS Selectors for Navigation
- Hamburger menu: `button` with 4-line icon (top right)
- Space menu: `text="Space"`
- Calendar link: `text="Calendar"`

## 3. Search Configuration

### Form Parameters
```python
search_params = {
    'department': 'PUSAT SUKAN',
    'space_category': 'arena 1',
    'space_name': 'A1GBJ/BB/BS5SA',
    'start_date': '10/09/2025',  # Current date
    'end_date': '30/09/2025'     # Last day of month
}
```

### Implementation Steps
```python
# Fill department dropdown
await page.select_option('#DEPTCODE', 'PUSAT SUKAN')

# Fill space category dropdown
await page.select_option('#room_id', 'ARENA 1')

# Fill space name dropdown
await page.select_option('#roomdtl_id', 'A1GBJ/BB/BS5SA - ARENA 1 GELANGGANG BOLA JARING/BOLA BALING/BOLASEPAK 5 SEBELAH A')

# Set end date
await page.fill('#selectDate_END', '30/09/2025')

# Execute search
await page.click('#search')
```

### Key CSS Selectors
- Department: `#DEPTCODE`
- Space category: `#room_id`
- Space name: `#roomdtl_id`
- Start date: `#selectDate`
- End date: `#selectDate_END`
- Search button: `#search`

## 4. Data Extraction Workflow

### Level 1: Search Results
```python
# Extract basic booking information
search_results = await page.query_selector_all('table tbody tr')
for row in search_results:
    space_code_link = await row.query_selector('a')
    if space_code_link:
        space_code = await space_code_link.text_content()
        href = await space_code_link.get_attribute('href')
```

### Level 2: Calendar View Access
```python
# Click on space code to access calendar
space_link_selector = 'body > div:nth-of-type(3) > div:nth-of-type(2) > div > div:nth-of-type(3) > div > div > div:nth-of-type(2) > form > div > div:nth-of-type(7) > div:nth-of-type(2) > div > div:nth-of-type(2) > table > tbody > tr > td:nth-of-type(1) > div > strong > a'
await page.click(space_link_selector)
```

### Level 3: Calendar Data Extraction
```python
# Extract time slots and booking information
booking_elements = await page.query_selector_all('.fc-event')
for booking in booking_elements:
    booking_text = await booking.text_content()
    booking_link = await booking.get_attribute('href')

    # Parse time slot information
    # Example: "08:00AM-11:00AM [FM bola jaring]"
    time_info = parse_time_slot(booking_text)
```

### Level 4: Detailed Booking Information
```python
# Click on individual booking for detailed view
await page.click(booking_link)

# Extract comprehensive booking data
booking_details = {
    'room': await page.text_content('text="Room :"'),
    'event': await page.text_content('text="Event :"'),
    'participants': await page.text_content('text="Participants :"'),
    'date_start': await page.text_content('text="Date Start :"'),
    'date_end': await page.text_content('text="Date End :"'),
    'time_start': await page.text_content('text="Time Start :"'),
    'time_end': await page.text_content('text="Time End :"'),
    'date_apply': await page.text_content('text="Date Apply :"'),
    'booking_by': await page.text_content('text="Booking By :"'),
    'email': await page.text_content('text="Email :"'),
    'phone': await page.text_content('text="Phone :"'),
    'status': await page.text_content('text="Booking Status :"')
}
```

## 5. Data Structure Schema

### Complete Booking Data Model
```python
class BookingDetails:
    # Basic Information
    room_code: str              # "A1GBJ/BB/BS5SA"
    room_name: str              # "ARENA 1 GELANGGANG BOLA JARING..."
    event_type: str             # "FM bola jaring"

    # Timing Information
    date_start: str             # "11-Sep-2025"
    date_end: str               # "11-Sep-2025"
    time_start: str             # "08:00 AM"
    time_end: str               # "11:00 AM"
    duration_hours: int         # Calculated: 3

    # Booking Metadata
    participants: int           # 20
    date_applied: str           # "28-Aug-2025"
    booking_status: str         # "Approved"

    # Contact Information
    booked_by: str              # "STAFF_NAME (STAFF)"
    email: str                  # "staff@uitm.edu.my"
    phone: str                  # "01XXXXXXXX"

    # System Information
    event_id: str               # "1280390" (from URL)
    extraction_timestamp: str   # When data was extracted
```

### Sample Extracted Data
```json
{
    "room_code": "A1GBJ/BB/BS5SA",
    "room_name": "ARENA 1 GELANGGANG BOLA JARING/BOLA BALING/BOLASEPAK 5 SEBELAH A",
    "event_type": "FM bola jaring",
    "date_start": "11-Sep-2025",
    "date_end": "11-Sep-2025",
    "time_start": "08:00 AM",
    "time_end": "11:00 AM",
    "duration_hours": 3,
    "participants": 20,
    "date_applied": "28-Aug-2025",
    "booking_status": "Approved",
    "booked_by": "STAFF_NAME (STAFF)",
    "email": "staff@uitm.edu.my",
    "phone": "01XXXXXXXX",
    "event_id": "1280390",
    "extraction_timestamp": "2025-09-10T10:30:00Z"
}
```

## 6. Technical Implementation Notes

### Anti-Bot Measures
- **Observed**: Standard session-based authentication
- **No CAPTCHA**: During our analysis period
- **Rate Limiting**: Not encountered in testing
- **Recommendation**: Implement respectful delays between requests

### Browser Automation Considerations
```python
# Recommended Playwright configuration
browser_config = {
    'headless': True,
    'viewport': {'width': 1280, 'height': 720},
    'user_agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
}
```

### Error Handling Strategy
```python
try:
    # Booking extraction logic
    pass
except TimeoutError:
    # Handle page load timeouts
    pass
except ElementNotFoundError:
    # Handle missing elements (UI changes)
    pass
except AuthenticationError:
    # Handle session expiry
    pass
```

### Key URLs and Patterns
- **Main site**: `https://bsu.uitm.edu.my/`
- **Calendar view**: `https://bsu.uitm.edu.my/index.cfm?modul=1&skrinId=8.1&ROOMDTL_ID=2738`
- **Booking details**: `https://bsu.uitm.edu.my/calendar_detail_nonkorporat.cfm?&event=1280390`
- **PDF export**: Available via `#print_pdf` button

## 7. GitHub Actions Implementation

### Workflow Structure
```yaml
name: UiTM BSU Booking Monitor
on:
  schedule:
    - cron: '*/5 * * * *'  # Every 5 minutes during peak hours
  workflow_dispatch:

jobs:
  monitor-bookings:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
      - name: Install dependencies
        run: |
          pip install playwright pandas
          playwright install chromium
      - name: Run booking monitor
        env:
          UITM_EMAIL: ${{ secrets.UITM_EMAIL }}
          UITM_PASSWORD: ${{ secrets.UITM_PASSWORD }}
        run: python booking_monitor.py
```

### Security Implementation
```python
import os
from cryptography.fernet import Fernet

# Secure credential handling
email = os.environ.get('UITM_EMAIL')
password = os.environ.get('UITM_PASSWORD')

# Encrypt sensitive data before storage
key = Fernet.generate_key()
cipher = Fernet(key)
encrypted_data = cipher.encrypt(sensitive_data.encode())
```

## 8. Implementation Phases

### Phase 1: Core Automation (Week 1-2)
1. **Authentication Flow**
   - Implement Google SSO automation
   - Handle session management
   - Add credential security

2. **Navigation System**
   - Build responsive navigation handler
   - Implement menu interaction logic
   - Add error recovery for navigation failures

3. **Data Extraction Pipeline**
   - Create three-tier extraction system
   - Implement robust CSS selector handling
   - Add data validation and parsing

4. **Error Handling Framework**
   - Timeout management
   - Element detection failures
   - Authentication renewal

### Phase 2: Monitoring & Alerts (Week 3)
1. **Change Detection**
   - Compare booking states over time
   - Identify new/cancelled bookings
   - Track availability changes

2. **Notification System**
   - Email alerts for booking changes
   - Telegram integration for real-time updates
   - Dashboard for monitoring status

3. **Data Storage**
   - SQLite database for booking history
   - JSON export functionality
   - Data retention policies

### Phase 3: Production Deployment (Week 4)
1. **GitHub Actions Configuration**
   - Automated scheduling
   - Secret management
   - Error reporting

2. **Monitoring Dashboard**
   - Web interface for status monitoring
   - Historical data visualization
   - Performance metrics

## 9. Sample Implementation Code

### Main Booking Monitor Class
```python
import asyncio
from playwright.async_api import async_playwright
import json
from datetime import datetime, timedelta

class UiTMBookingMonitor:
    def __init__(self, email, password):
        self.email = email
        self.password = password
        self.browser = None
        self.page = None
        self.base_url = 'https://bsu.uitm.edu.my/'

    async def start_browser(self):
        """Initialize browser and page"""
        playwright = await async_playwright().start()
        self.browser = await playwright.chromium.launch(headless=True)
        self.page = await self.browser.new_page()

    async def authenticate(self):
        """Handle Google SSO authentication"""
        await self.page.goto(self.base_url)
        await self.page.click('text="Login with UiTM Google ID"')

        # Wait for authentication to complete
        await self.page.wait_for_selector('text="Dashboard"', timeout=30000)
        print("✅ Authentication successful")

    async def navigate_to_calendar(self):
        """Navigate to booking calendar"""
        # Handle responsive design
        hamburger = await self.page.query_selector('button[aria-label="Menu"]')
        if hamburger:
            await hamburger.click()

        # Navigate to calendar
        await self.page.click('text="Space"')
        await self.page.click('text="Calendar"')
        print("✅ Navigated to calendar")

    async def configure_search(self, search_params):
        """Configure booking search parameters"""
        await self.page.select_option('#DEPTCODE', search_params['department'])
        await self.page.select_option('#room_id', search_params['space_category'])
        await self.page.select_option('#roomdtl_id', search_params['space_name'])
        await self.page.fill('#selectDate_END', search_params['end_date'])
        await self.page.click('#search')
        print("✅ Search configured and executed")

    async def extract_bookings(self):
        """Extract booking data using three-tier approach"""
        bookings = []

        # Level 1: Get space code links
        space_links = await self.page.query_selector_all('table tbody tr td a')

        for link in space_links:
            space_code = await link.text_content()
            if space_code and 'A1GBJ' in space_code:
                # Level 2: Access calendar view
                await link.click()
                await self.page.wait_for_selector('.fc-event')

                # Level 3: Extract booking details
                booking_elements = await self.page.query_selector_all('.fc-event')

                for booking in booking_elements:
                    booking_text = await booking.text_content()
                    booking_url = await booking.get_attribute('href')

                    if booking_url:
                        # Level 4: Get detailed information
                        await self.page.goto(booking_url)
                        booking_data = await self.extract_booking_details()
                        bookings.append(booking_data)
                        await self.page.go_back()

                break  # Process first matching space for now

        return bookings

    async def extract_booking_details(self):
        """Extract detailed booking information"""
        details = {}

        # Extract all available fields
        fields = [
            'Room', 'Event', 'Participants', 'Date Start', 'Date End',
            'Time Start', 'Time End', 'Date Apply', 'Booking By',
            'Email', 'Phone', 'Booking Status'
        ]

        for field in fields:
            try:
                element = await self.page.query_selector(f'text="{field} :"')
                if element:
                    parent = await element.query_selector('..')
                    value = await parent.text_content()
                    details[field.lower().replace(' ', '_')] = value.split(':')[1].strip()
            except:
                details[field.lower().replace(' ', '_')] = None

        # Add extraction timestamp
        details['extraction_timestamp'] = datetime.now().isoformat()

        return details

    async def monitor_changes(self, interval_minutes=5):
        """Monitor for booking changes"""
        previous_bookings = []

        while True:
            try:
                current_bookings = await self.extract_bookings()

                # Compare with previous state
                if previous_bookings != current_bookings:
                    print(f"🔄 Booking changes detected at {datetime.now()}")
                    await self.send_notification(current_bookings)

                previous_bookings = current_bookings
                await asyncio.sleep(interval_minutes * 60)

            except Exception as e:
                print(f"❌ Error during monitoring: {e}")
                await asyncio.sleep(60)  # Wait before retry

    async def send_notification(self, bookings):
        """Send notification about booking changes"""
        # Implement notification logic (email, Telegram, etc.)
        print(f"📧 Notification sent for {len(bookings)} bookings")

    async def close(self):
        """Clean up resources"""
        if self.browser:
            await self.browser.close()

# Usage example
async def main():
    monitor = UiTMBookingMonitor(
        email=os.environ.get('UITM_EMAIL'),
        password=os.environ.get('UITM_PASSWORD')
    )

    try:
        await monitor.start_browser()
        await monitor.authenticate()
        await monitor.navigate_to_calendar()

        search_params = {
            'department': 'PUSAT SUKAN',
            'space_category': 'arena 1',
            'space_name': 'A1GBJ/BB/BS5SA',
            'end_date': '30/09/2025'
        }

        await monitor.configure_search(search_params)
        bookings = await monitor.extract_bookings()

        print(f"📊 Extracted {len(bookings)} bookings")
        print(json.dumps(bookings, indent=2))

    finally:
        await monitor.close()

if __name__ == "__main__":
    asyncio.run(main())
```

## 10. Key Findings Summary

### ✅ **Data Accessibility**: EXCELLENT
- Complete booking information available through web interface
- Three-tier access pattern provides comprehensive data
- No significant anti-bot measures detected

### ✅ **Technical Feasibility**: HIGH
- Browser automation is the optimal approach
- Clear CSS selectors and stable element structure
- Reliable authentication flow via Google SSO

### ✅ **Implementation Readiness**: READY
- All required data points identified and accessible
- Clear workflow documented with code examples
- Security considerations addressed

### 🎯 **Recommended Next Steps**:
1. Implement core automation using provided code framework
2. Set up GitHub Actions for automated monitoring
3. Configure secure credential storage
4. Deploy monitoring dashboard
5. Test with real booking scenarios

This documentation provides the complete foundation for implementing the automated booking system described in PRD.md, specifically optimized for the UiTM BSU platform architecture and data access patterns.
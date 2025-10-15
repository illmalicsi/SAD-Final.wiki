# Testing Invoice Number in Notifications

## The Fix Applied

**Problem:** Customer notifications didn't show invoice number after booking approval.

**Root Cause:** CustomerManagement was sending the original booking object to NotificationService instead of the updated one with invoice_id from the backend.

**Solution:** Modified CustomerManagement to use the updated booking data from API response.

## Files Changed

### 1. `dbemb/src/Components/CustomerManagement.jsx`
```javascript
// BEFORE (line ~503)
NotificationService.notifyBookingConfirmed(booking);

// AFTER (line ~503-507)
const updatedBooking = data.booking || booking;
console.log('💰 Updated booking with invoice:', updatedBooking);
NotificationService.notifyBookingConfirmed(updatedBooking);
```

### 2. `dbemb/src/services/notificationService.js`
Added debug logging:
```javascript
console.log('📬 NotificationService: Creating booking confirmation for:', booking);
console.log('💰 Invoice ID:', booking.invoice_id);
```

## How to Test

### Step 1: Start Backend and Frontend
```bash
# Terminal 1 - Backend
cd backend
npm start

# Terminal 2 - Frontend  
cd dbemb
npm start
```

### Step 2: Create a Test Booking

1. **Open browser console** (F12) to see logs
2. **Go to Booking page** (as customer)
3. **Fill out the form:**
   - Name: Test Customer
   - Email: testcustomer@email.com *(must match a user account)*
   - Phone: 09171234567
   - Service: Studio Rental
   - Date: Tomorrow
   - Time: 10:00 AM - 12:00 PM
   - Location: Davao Studio
4. **Submit booking**

### Step 3: Check User Account Exists

**Important:** Invoice is only created if customer has a user account!

Open browser console and run:
```javascript
// Check if user exists
fetch('http://localhost:5000/api/users', {
  headers: { 'Authorization': 'Bearer ' + localStorage.getItem('authToken') }
})
.then(r => r.json())
.then(d => console.log('Users:', d.users.map(u => u.email)))
```

If `testcustomer@email.com` is not in the list:
1. Go to User Management
2. Create user with email: testcustomer@email.com
3. Then create the booking again

### Step 4: Approve the Booking

1. **Login as Admin**
2. **Go to Customer Management**
3. **Find the pending booking**
4. **Click "Approve"** (or "Approve All Pending")

**Watch the console logs - you should see:**
```
🔵 CustomerManagement: Approving booking 123 Full booking: {...}
📡 Making PUT request to: http://localhost:5000/api/bookings/123/status
💰 Creating invoice for user 1, amount: ₱5000
✅ Invoice #1 created successfully
📥 Response status: 200 OK
📦 Response data: {success: true, booking: {..., invoice_id: 1}}
💰 Updated booking with invoice: {id: 123, ..., invoice_id: 1}
📬 NotificationService: Creating booking confirmation for: {id: 123, invoice_id: 1, ...}
💰 Invoice ID: 1
✅ CustomerManagement: Booking approved successfully
```

### Step 5: Check Customer Notification

1. **Logout from admin**
2. **Login as customer** (testcustomer@email.com)
3. **Click notification bell** 🔔
4. **View the notification**

**Expected notification text:**
```
Your booking for "Studio Rental" on [date] has been confirmed. 
Invoice #1 has been generated. Please proceed with payment.
```

**If you see this ✅:**
- Invoice number is shown
- Payment link is clickable
- Invoice ID is in notification data

**If you DON'T see invoice number ❌:**
- Check backend logs for "Creating invoice for user..."
- Check if user account exists with matching email
- Check console for "Updated booking with invoice"

### Step 6: Verify Invoice in Payment Section

1. **Stay logged in as customer**
2. **Go to Dashboard → Payment**
3. **Should see the invoice:**
   - Invoice #1
   - Amount: ₱5,000
   - Description: "Booking for Studio Rental on [date]"
   - Status: Pending

## Troubleshooting

### No Invoice Number in Notification

**Check 1: User Account**
```bash
# Backend logs should show:
💰 Creating invoice for user 1, amount: ₱5000
✅ Invoice #1 created successfully

# If you see instead:
⚠️ No user account found for email: testcustomer@email.com
```
→ **Solution:** Create user account with matching email

**Check 2: Backend Response**
```javascript
// Frontend console should show:
📦 Response data: {success: true, booking: {..., invoice_id: 1}}
💰 Updated booking with invoice: {..., invoice_id: 1}
```
→ If invoice_id is missing, check backend logs for errors

**Check 3: NotificationService**
```javascript
// Should see:
📬 NotificationService: Creating booking confirmation for: {id: 123, invoice_id: 1, ...}
💰 Invoice ID: 1
```
→ If invoice_id is null/undefined, the updated booking wasn't passed

### Invoice Not in Payment Section

1. Check if you're logged in as the same user (email must match)
2. Refresh the Payment page
3. Check backend database:
```sql
SELECT * FROM invoices ORDER BY created_at DESC LIMIT 1;
```

### Backend Not Creating Invoice

Check `backend/routes/bookings.js` has:
```javascript
const billingService = require('../services/billingService'); // Line 5
```

And the invoice creation code (lines 168-191)

## Success Criteria ✅

- [ ] Customer creates booking
- [ ] Admin approves booking
- [ ] Backend creates invoice (check logs)
- [ ] Invoice ID returned in API response
- [ ] CustomerManagement uses updated booking
- [ ] NotificationService receives invoice_id
- [ ] Customer sees "Invoice #X has been generated"
- [ ] Invoice appears in Payment section
- [ ] Payment link in notification works

## Notes

- Invoices are **only created for users with accounts**
- Email must match exactly (case-insensitive)
- If invoice creation fails, booking approval still succeeds
- Invoice default amount is ₱5,000 (can customize in backend)
- Invoice status starts as "pending"

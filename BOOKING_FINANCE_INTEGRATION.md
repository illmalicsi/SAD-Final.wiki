# Booking to Finance Integration Guide

## Overview
Your booking system is now fully connected to the finance/billing system! Here's how it works:

## Workflow

### 1. Customer Books a Service (Booking.jsx)
- Customer fills out the booking form
- Booking is created with status: `pending`
- Booking data is saved to MySQL database via API

### 2. Admin Approves Booking (CustomerManagement.jsx)
- Admin reviews the booking in Customer Management
- Clicks "Approve" button
- Backend automatically:
  - ✅ Updates booking status to `approved`
  - ✅ **Automatically creates an invoice** in the billing system
  - ✅ Sends notification to customer with invoice number

### 3. Invoice is Generated Automatically (Backend)
**Location:** `backend/routes/bookings.js` (line 165-190)

When a booking is approved:
```javascript
// Find user by email
// Create invoice with booking amount
// Link invoice to the booking
```

**Invoice Details:**
- Amount: `estimated_value` from booking (default: ₱5,000)
- Description: "Booking for {service} on {date}"
- Status: `pending` (awaiting payment)
- User: Linked by email

### 4. Customer Receives Notification
**Location:** `dbemb/src/services/notificationService.js`

Notification includes:
- ✅ Booking confirmation
- ✅ Invoice number (if user has account)
- ✅ Payment details (bank, GCash info)
- ✅ Clickable "payment" link
- ✅ Amount breakdown (50% down payment option)

### 5. Customer Can View Invoice (Dashboard → Payment)
**For Customers with Accounts:**
- Log in to dashboard
- Go to "Payment" section
- See pending invoices with booking details
- Process payment

**For Customers Without Accounts:**
- Receive notification with payment details
- Can pay via bank transfer/GCash
- Send proof of payment via email

### 6. Admin Processes Payment (Payment.jsx)
- Admin goes to Dashboard → Payment
- Sees all pending invoices
- Processes payment when proof is received
- Invoice status changes to `paid`

### 7. Transaction History (TransactionHistory.jsx)
- All payments are recorded
- Users can view their transaction history
- Shows invoice ID, amount, date, status

## Database Flow

```
bookings table
    ↓ (when approved)
invoices table (automatically created)
    ↓ (when paid)
transactions table (payment recorded)
```

## Files Modified for Integration

### Backend
1. **`backend/routes/bookings.js`**
   - Added `billingService` import
   - Modified status update route to create invoice on approval

### Frontend
1. **`dbemb/src/services/notificationService.js`**
   - Updated notification to include invoice ID
   - Added payment details to notification data

## How to Test

### Test Full Flow:
1. **Create a Booking:**
   - Go to Booking page (as customer)
   - Fill form and submit
   - Check that booking appears in Customer Management

2. **Approve Booking:**
   - Login as admin
   - Go to Customer Management
   - Find the pending booking
   - Click "Approve All Pending" or individual approve button
   - **Check backend logs** - you should see: "💰 Creating invoice..."

3. **Check Invoice Created:**
   - Go to Dashboard → Payment
   - Should see new invoice for the booking
   - Invoice amount matches booking estimated value

4. **Check Customer Notification:**
   - View notification (as customer)
   - Should include invoice number
   - Click "payment" link to see payment modal

5. **Process Payment:**
   - Admin can mark invoice as paid in Payment section
   - Transaction appears in Transaction History

## Important Notes

### User Account Required for Invoice
- **Invoices are only created if customer has a user account**
- System looks up user by booking email
- If no account exists, notification still sent but no invoice created
- Customer can still pay via payment details in notification

### Payment Options
Two payment methods supported:
1. **Down Payment (50%)** - ₱2,500 for ₱5,000 booking
2. **Full Payment (100%)** - ₱5,000

### Payment Methods
- Bank Transfer (BPI)
- GCash
- Credit/Debit Cards (future)
- Over the Counter (future)

## API Endpoints Used

```
POST   /api/bookings              - Create booking
PUT    /api/bookings/:id/status   - Approve/reject (creates invoice)
POST   /api/billing/invoices      - Create invoice (automatic)
GET    /api/billing/invoices      - View all invoices
POST   /api/billing/payments      - Process payment
GET    /api/billing/transactions  - View transaction history
```

## Troubleshooting

### Invoice Not Created?
1. Check if customer has user account with same email
2. Check backend logs for invoice creation errors
3. Verify `billingService.generateInvoice()` is working

### Can't See Invoice in Payment?
1. Make sure you're logged in as admin
2. Check that invoice was created (backend logs)
3. Refresh the page

### Payment Not Processing?
1. Check authentication token
2. Verify invoice ID is correct
3. Check backend billing service logs

## Future Enhancements

### Potential Additions:
- [ ] Automatic payment reminders
- [ ] Payment proof upload
- [ ] Online payment gateway integration
- [ ] Installment plans
- [ ] Discount codes
- [ ] Receipt generation (PDF)
- [ ] Email invoice to customer
- [ ] SMS payment notifications

## Summary

✅ **Automatic Invoice Generation** - When booking approved
✅ **Customer Notifications** - With invoice number and payment details
✅ **Payment Tracking** - Through Payment and Transaction History
✅ **Seamless Integration** - Booking → Invoice → Payment → Transaction
✅ **User-Friendly** - Clickable payment link in notifications

Your booking system is now fully integrated with finance! 🎉💰

# BigCommerce Promotion Manager - Installation Guide

## 📋 Prerequisites

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Composer
- cPanel hosting or VPS
- BigCommerce store

## 🚀 Installation Steps

### 1. Upload Files

Upload all files to your hosting:
```
/public_html/promo-manager/
```

### 2. Install Dependencies

SSH into your server and run:
```bash
cd /public_html/promo-manager
composer install
```

### 3. Configure Environment

Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Edit `.env` with your credentials:
```ini
BC_STORE_HASH=your_store_hash
BC_CLIENT_ID=your_client_id
BC_CLIENT_SECRET=your_client_secret
BC_ACCESS_TOKEN=your_access_token

DB_HOST=localhost
DB_NAME=promo_manager
DB_USER=your_db_user
DB_PASS=your_db_password

APP_URL=https://yourdomain.com/promo-manager
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your_secure_password
SECRET_CRON_KEY=random_string_xyz

CUSTOM_FIELD_NAME=Promocija
```

### 4. Create Database

In cPanel → MySQL Databases:
1. Create database: `promo_manager`
2. Create user and assign to database
3. Grant all privileges

### 5. Run Installation

Visit in browser:
```
https://yourdomain.com/promo-manager/install/install.php
```

### 6. Set Up Cron Job

In cPanel → Cron Jobs:

**For hourly sync:**
```
0 * * * * /usr/bin/php /home/username/public_html/promo-manager/index.php?route=cron&key=your_secret_key
```

### 7. Register as BigCommerce App (Optional)

#### Create App in BigCommerce DevTools

1. Go to: https://devtools.bigcommerce.com
2. Create New App
3. Fill in details:

**App Information:**
- Name: `Promotion Manager Pro`
- Description: `Advanced multi-promotion management`
- Category: `Marketing`

**Technical Details:**
- Auth Callback URL: `https://yourdomain.com/promo-manager/bigcommerce-app/auth.php`
- Load Callback URL: `https://yourdomain.com/promo-manager/bigcommerce-app/load.php`
- Uninstall Callback URL: `https://yourdomain.com/promo-manager/bigcommerce-app/uninstall.php`

**OAuth Scopes:**
- Products: `modify`
- Content: `read-only`
- Marketing: `modify`

4. Save and copy Client ID & Client Secret to `.env`

#### Test Installation

1. Click "Install" in DevTools
2. Authorize the app
3. You should be redirected to the dashboard

## 🎯 Features Overview

### Custom Field Integration

The app automatically adds a custom field to products:
- **Field Name:** `Promocija` (configurable in .env)
- **Field Value:** Name of the applied promotion

This allows you to:
- Filter products by promotion in BigCommerce admin
- Display promotion badges on storefront
- Track which products are in which promotions

### Priority System

When multiple promotions apply to the same product:
1. Higher priority number wins
2. If priority is equal, higher discount wins
3. Custom field shows the winning promotion name

### Example Use Cases

**Scenario 1: Black Friday Override**
```
Promotion A: "Summer Sale" - 20% - Priority 10
Promotion B: "Black Friday" - 50% - Priority 100
→ Product gets 50% discount + custom field "Black Friday"
```

**Scenario 2: Brand vs Category**
```
Promotion A: "Nike Products" - 25% - Priority 50
Promotion B: "All Shoes" - 15% - Priority 30
→ Nike shoes get 25% + custom field "Nike Products"
→ Other shoes get 15% + custom field "All Shoes"
```

## 🔧 Configuration Options

### Custom Field Name

Change in `.env`:
```ini
CUSTOM_FIELD_NAME=SpecialOffer
```

### Sync Frequency

Modify cron job timing:
- Every 30 min: `*/30 * * * *`
- Every 2 hours: `0 */2 * * *`
- Daily at 2 AM: `0 2 * * *`

### Rate Limiting

Adjust in `app/Services/BigCommerceAPI.php`:
```php
if ($this->requestCount % 3 == 0) {
    usleep(1000000); // Change delay
}
```

## 🐛 Troubleshooting

### Issue: "Database connection failed"
- Check `.env` database credentials
- Verify database exists
- Test MySQL connection

### Issue: "API Error 401"
- Verify BC_ACCESS_TOKEN is correct
- Check API token hasn't expired
- Confirm scope permissions

### Issue: "No products updated"
- Check promotion date range
- Verify filters return products
- Review sync logs for details

### Issue: Custom field not appearing
- Verify BC_ACCESS_TOKEN has Products:modify scope
- Check BigCommerce API rate limits
- Review error logs

## 📊 Monitoring

### Check Sync Status
Dashboard → View last sync time and product count

### Review Logs
Logs tab → Detailed sync information with debug output

### Database Queries
```sql
-- Products currently in promotions
SELECT * FROM promotion_products;

-- Recent sync logs
SELECT * FROM sync_log ORDER BY synced_at DESC LIMIT 10;

-- Active promotions
SELECT * FROM promotions WHERE status = 'active';
```

## 🔐 Security Best Practices

1. **Strong passwords:** Use complex ADMIN_PASSWORD
2. **Secret keys:** Generate random SECRET_CRON_KEY
3. **File permissions:** Set .env to 600
4. **HTTPS only:** Always use SSL certificate
5. **Regular updates:** Keep dependencies updated

## 📞 Support

For issues or questions:
- Check logs: `/error_log`
- Review sync log table
- Enable debug mode in config

## 🎉 Success Checklist

- [ ] Composer dependencies installed
- [ ] .env configured correctly
- [ ] Database tables created
- [ ] Can log into admin dashboard
- [ ] Test promotion created
- [ ] Manual sync successful
- [ ] Custom fields appearing on products
- [ ] Cron job scheduled
- [ ] (Optional) BigCommerce app registered

Your Promotion Manager is now ready to use!

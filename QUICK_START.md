# HYPHEN QA LAB - Quick Start Guide

## 🚀 Get Started in 5 Minutes

---

## For First-Time Users

### Step 1: Access the Application

**Option A: Web Browser**
1. Open your web browser (Chrome, Safari, Edge, Firefox)
2. Navigate to: `https://qalab.hyphencable.com`
3. The application loads instantly - no login required!

**Option B: Install as App**
1. Open in browser (see above)
2. Look for "Install" icon in address bar
3. Click "Install" or "Add to Home Screen"
4. Launch from your home screen/desktop

### Step 2: Explore the Dashboard

The dashboard shows you:
- 📊 Today's statistics
- 🧪 Recent samples
- 📄 Latest reports
- 🎯 BIS licences
- ⚙️ Quick actions

### Step 3: Register Your First Sample

1. Click **"🧪 Samples"** in navigation
2. Click **"+ New Sample"** button
3. Fill in the form:
   - Sample Number: `SM-2026-001`
   - Sample Type: Choose `Raw Material` or `Finished Goods`
   - Material/Cable Type: Select from dropdown
   - Customer Name: Enter customer name
   - Batch & Drum Numbers: Enter identifiers
   - Date: Select date (default is today)
4. Click **"Save Sample"**
5. ✅ Done! Your sample is registered

### Step 4: Try a Calculator

1. Click **"🧮 Calculators"**
2. Select **"Conductor Resistance Calculator"**
3. Enter values:
   - Conductor Diameter: `1.5` mm
   - Length: `1000` meters
   - Material: Select `Copper`
4. Click **"Calculate"**
5. See instant result! ⚡

### Step 5: Enable Dark Mode (Optional)

1. Click the **🌙** icon in header
2. Dark mode activates instantly
3. Click **☀️** to switch back to light mode

**Congratulations! You're ready to use HYPHEN QA LAB!** 🎉

---

## For Developers

### Local Development Setup

```bash
# 1. Clone repository
git clone https://github.com/hyphen-cable/qa-lab.git
cd qa-lab

# 2. Install dependencies
npm install

# 3. Setup environment
cp .env.example .env
# Edit .env with your database credentials

# 4. Setup database
npx drizzle-kit push

# 5. Start development server
npm run dev

# 6. Open browser
open http://localhost:3000
```

### Production Deployment

```bash
# 1. Build application
npm run build

# 2. Start production server
npm start

# Or use PM2
pm2 start npm --name "hyphen-qa-lab" -- start
```

---

## Common Tasks

### Register a Sample
**Navigation**: Dashboard → Samples → + New Sample

**Time**: 30 seconds

**Required Fields**:
- Sample Number ✅
- Sample Type ✅
- Material/Cable Type ✅
- Date Received ✅

### Generate a Report
**Navigation**: Dashboard → Reports → New Report

**Time**: 2-3 minutes

**Steps**:
1. Select sample
2. Enter test data
3. Review results
4. Add tester/approver names
5. Generate PDF

### Use Calculator
**Navigation**: Dashboard → Calculators → Select Calculator

**Time**: 10 seconds

**Available**:
- ⚡ Conductor Resistance
- 📉 Voltage Drop
- ⚖️ Cable Weight
- 🔌 Current Capacity

### Add Equipment
**Navigation**: Dashboard → Equipment → + Add Equipment

**Time**: 1 minute

**Required**:
- Equipment Name ✅
- Serial Number ✅
- Calibration Date
- Next Due Date

### Create NCR
**Navigation**: Dashboard → NCR → + New NCR

**Time**: 2 minutes

**Required**:
- NCR Number ✅
- Issue Description ✅
- Severity ✅

---

## Keyboard Shortcuts

- `Alt + D` → Dashboard
- `Alt + S` → Samples
- `Alt + R` → Reports
- `Alt + C` → Calculators
- `Ctrl + /` → Toggle Dark Mode

---

## Mobile Usage

### Install on Android
1. Open Chrome
2. Go to application URL
3. Tap menu (⋮)
4. Select "Add to Home screen"
5. Tap "Install"
6. Done! Launch from home screen

### Install on iOS
1. Open Safari
2. Go to application URL
3. Tap Share button (□↑)
4. Scroll and tap "Add to Home Screen"
5. Tap "Add"
6. Done! Launch from home screen

### Offline Mode
**Works automatically!**
- Open app once while online
- Service worker caches everything
- Use fully offline anytime
- Data syncs when back online

---

## Sample Workflows

### Daily Testing Routine

```
8:00 AM  → Open Dashboard
         → Check pending samples
         → Review calibration alerts

9:00 AM  → Register new samples
         → Assign to testing queue

10:00 AM → Conduct tests
         → Record measurements
         → Compare with standards

12:00 PM → Lunch break

1:00 PM  → Continue testing
         → Generate reports
         → Review PASS/FAIL

3:00 PM  → Update equipment records
         → Create NCRs if needed

4:00 PM  → Review day's statistics
         → Plan tomorrow's tests

5:00 PM  → Backup data (weekly)
```

### Quality Audit Preparation

```
Day 1: Generate all reports for period
Day 2: Review test data and trends
Day 3: Check equipment calibration
Day 4: Verify NCR closure
Day 5: Print required documents
```

---

## Tips & Tricks

### Pro Tips

1. **Use Dark Mode** in bright sunlight on tablets
2. **Install as App** for faster access
3. **Backup Weekly** - Download data every Friday
4. **Use Calculators** before testing to verify expected values
5. **Add Remarks** for every unusual observation
6. **Review Dashboard** every morning
7. **Update Equipment** immediately after calibration
8. **Close NCRs** promptly after resolution

### Data Entry Tips

- Use consistent sample numbering (e.g., `SM-2026-001`)
- Always fill customer name for traceability
- Add detailed remarks for failed tests
- Double-check measurements before saving
- Use today's date by default

### Report Tips

- Review all data before generating
- Get supervisor approval for critical tests
- Print important reports immediately
- Archive reports by month
- Include all relevant test data

---

## Troubleshooting

### Application won't load
**Solution**: Clear browser cache and reload

### Data not saving
**Solution**: Check browser storage quota

### Calculator not working
**Solution**: Check all fields are filled correctly

### Report not generating
**Solution**: Ensure all required test data is entered

### Offline mode not working
**Solution**: Open app once while online first

---

## Getting Help

### Documentation
- 📖 [User Manual](USER_MANUAL.md) - Complete guide
- 🔧 [API Docs](API_DOCUMENTATION.md) - Developer reference
- 🚀 [Deployment](DEPLOYMENT.md) - Production setup
- 📋 [Contributing](CONTRIBUTING.md) - Development guide

### Support
- **Email**: support@hyphencable.com
- **Phone**: +91-XXXX-XXXXXX
- **Website**: www.hyphencable.com

### Training
- **Duration**: 1 hour
- **Format**: Hands-on session
- **Contact**: training@hyphencable.com

---

## Next Steps

### After Quick Start

1. ✅ Read [User Manual](USER_MANUAL.md)
2. ✅ Register 5 sample entries
3. ✅ Generate 2 test reports
4. ✅ Try all calculators
5. ✅ Add equipment to system
6. ✅ Explore all registers
7. ✅ Customize settings
8. ✅ Schedule training session

### Advanced Features

- Multi-sample batch testing
- Custom report templates
- Advanced search and filters
- Data export and backup
- Equipment maintenance tracking
- Trend analysis (coming soon)

---

## Frequently Asked Questions

**Q: Do I need to login?**
A: No! The application works without login for authorized personnel.

**Q: Does it work offline?**
A: Yes! Full functionality available offline after first load.

**Q: Can I use on mobile?**
A: Absolutely! Optimized for tablets and smartphones.

**Q: How do I backup data?**
A: Go to Settings → Data Management → Backup Data

**Q: Is data secure?**
A: Yes! Stored locally on your device and optionally on secure server.

**Q: Can I print reports?**
A: Yes! Use the Print button on any report.

**Q: How many samples can I store?**
A: Unlimited! (Limited only by storage capacity)

**Q: Can I export data?**
A: Yes! Download as JSON from Settings.

---

## Video Tutorials (Coming Soon)

- [ ] Dashboard Overview (2 min)
- [ ] Sample Registration (3 min)
- [ ] Cable Testing Workflow (5 min)
- [ ] Report Generation (4 min)
- [ ] Calculator Usage (2 min)
- [ ] Equipment Management (3 min)
- [ ] NCR Process (4 min)

---

## Feedback

We value your feedback!

**Report Issues**: support@hyphencable.com
**Suggest Features**: features@hyphencable.com
**General Feedback**: feedback@hyphencable.com

---

## Welcome to HYPHEN QA LAB!

You're now ready to experience **Quality Beyond Standards**.

For detailed information, refer to the [User Manual](USER_MANUAL.md).

Happy Testing! 🧪

---

**HYPHEN CABLE INDUSTRIES PVT. LTD.**

© 2026 All Rights Reserved

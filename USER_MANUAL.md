# HYPHEN QA LAB - User Manual

## Professional Quality Assurance Laboratory Management System

**Version 1.0 | 2026**

---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Dashboard Overview](#dashboard-overview)
4. [Sample Management](#sample-management)
5. [Raw Material Testing](#raw-material-testing)
6. [Finished Cable Testing](#finished-cable-testing)
7. [Test Reports](#test-reports)
8. [Engineering Calculators](#engineering-calculators)
9. [Equipment Calibration](#equipment-calibration)
10. [NCR Management](#ncr-management)
11. [Registers](#registers)
12. [Settings](#settings)
13. [Offline Operation](#offline-operation)
14. [Best Practices](#best-practices)

---

## Introduction

Welcome to HYPHEN QA LAB, a state-of-the-art quality assurance laboratory management system designed specifically for Hyphen Cable Industries Pvt. Ltd.

### Key Benefits
- ✅ **No Login Required**: Start working immediately
- ✅ **Offline Ready**: Works without internet connection
- ✅ **Mobile Optimized**: Use on tablets and smartphones
- ✅ **BIS Compliant**: Full support for Indian standards
- ✅ **Professional Reports**: Generate publication-ready test reports
- ✅ **Engineering Tools**: Built-in calculators for common tasks

---

## Getting Started

### First Time Setup

1. **Open the Application**
   - Navigate to the application URL in your web browser
   - Recommended browsers: Chrome, Safari, Edge, Firefox

2. **Install as App (Optional)**
   - Click the "Install" button in your browser
   - Or select "Add to Home Screen" on mobile
   - Launch the app icon from your device

3. **Explore the Dashboard**
   - View the main dashboard with today's statistics
   - Familiarize yourself with the navigation menu
   - Toggle dark mode for comfortable viewing

### Navigation

**Desktop Navigation**: Top horizontal menu bar
**Mobile Navigation**: Hamburger menu (☰) in top-right corner

---

## Dashboard Overview

The dashboard provides real-time insights into laboratory operations:

### Key Metrics Cards
- **Today's Samples**: Number of samples received today
- **Today's Reports**: Test reports generated today
- **Passed**: Tests that passed today
- **Failed**: Tests that failed today
- **Pending Samples**: Samples awaiting testing
- **Calibration Due**: Equipment requiring calibration
- **Pass Rate**: Overall laboratory pass percentage

### BIS Licences Section
Displays all supported BIS standards:
- IS 694 Part 1 (PVC Insulated Cables)
- IS 1554 Part 1 (PVC Heavy Duty Cables)
- IS 7098 Part 1 (XLPE Insulated Cables)

### Recent Activity
Shows the latest test reports with:
- Report number
- Cable type and size
- Customer name
- PASS/FAIL status

### Quick Actions
Fast access to common tasks:
- New Sample
- New Report
- Calculators
- Registers

---

## Sample Management

### Registering a New Sample

1. **Navigate to Samples Page**
   - Click "🧪 Samples" in the navigation menu

2. **Click "+ New Sample"**

3. **Fill in Sample Details**
   - **Sample Number*** (Required): Unique identifier (e.g., SM-2026-001)
   - **Sample Type*** (Required): 
     - Raw Material
     - Finished Goods
   - **Material/Cable Type*** (Required): Select from dropdown
   - **Customer Name**: Name of customer/supplier
   - **Batch Number**: Manufacturing batch
   - **Drum Number**: Drum/reel identification
   - **Date Received*** (Required): Date sample arrived
   - **Status**: Pending/Tested/Passed/Failed
   - **Remarks**: Additional notes

4. **Click "Save Sample"**

### Viewing Samples

All registered samples appear in a table with:
- Sample Number
- Type (Raw Material/Finished Goods)
- Material
- Customer
- Date
- Status (color-coded)

### Sample Status Indicators
- 🟡 **PENDING**: Awaiting testing
- 🔵 **TESTED**: Testing completed
- 🟢 **PASSED**: Accepted
- 🔴 **FAILED**: Rejected

---

## Raw Material Testing

### Supported Materials

**Conductors**:
- Copper Rod, Copper Wire
- Aluminium Rod, Aluminium Wire

**Insulation Compounds**:
- PVC Compound (HR, FR, FRLS)
- XLPE Compound
- HFFR Compound
- LSZH Compound
- PE Compound

**Armour & Tapes**:
- Steel Tape Armour
- Steel Wire Armour
- GI Wire Armour
- Copper Tape Screen
- Copper Wire Screen
- Mylar Tape, Binder Tape
- Water Blocking Tape
- Fire Survival Tape
- Glass Mica Tape

**Accessories**:
- PP Filler
- Drain Wire
- Rip Cord
- Nylon Thread
- Separator Tape

### Testing Procedure

1. Select raw material type
2. Enter test parameters
3. Record measured values
4. System automatically compares with standards
5. View PASS/FAIL result
6. Add remarks if needed
7. Save test record

---

## Finished Cable Testing

### Supported Cable Types

- House Wire
- PVC Cable
- XLPE Cable
- Control Cable
- Power Cable (LT/HT)
- Flexible Cable
- Armoured/Unarmoured Cable
- Multicore/Single Core Cable
- AB Cable
- Instrumentation Cable

### BIS Standard Tests

#### IS 694 (PVC Insulated Cables)
1. **Conductor Resistance**
   - Measure DC resistance
   - Compare with standard values
   - Auto PASS/FAIL

2. **Insulation Resistance**
   - Measure insulation resistance
   - Check against minimum values
   - Record temperature

3. **High Voltage Test**
   - Apply test voltage
   - Record duration
   - Check for breakdown

4. **Insulation Thickness**
   - Measure at multiple points
   - Calculate average and minimum
   - Verify tolerance

#### IS 1554 (Heavy Duty Cables)
All IS 694 tests plus:
- Tensile Strength
- Elongation at Break
- Ageing Test (before/after)
- Heat Resistance

#### IS 7098 (XLPE Cables)
All electrical tests plus:
- Hot Set Test
- Heat Resistance Test
- Shrinkage Test
- Temperature Cycling

### Testing Workflow

```
Select Cable Type → Choose BIS Standard → 
Enter Measurements → Auto Validation → 
Generate Report → Quality Decision
```

---

## Test Reports

### Generating a Report

1. Navigate to "📄 Reports" page
2. Select a tested sample
3. Review test data
4. Add tester name and approver
5. Click "Generate Report"

### Report Contents

Professional test reports include:
- **Header Section**
  - Company logo
  - Company name and address
  - Report title

- **Sample Information**
  - Report number
  - Customer name
  - Project name
  - Cable type and size
  - Batch and drum numbers
  - Test date

- **Test Results Table**
  - Test name
  - Measured value
  - Standard value
  - Tolerance
  - Result (PASS/FAIL)

- **Conclusion**
  - Overall result
  - Remarks
  - Tested by
  - Approved by

- **Footer**
  - QR code (for verification)
  - Digital signature
  - Company footer

### Report Actions

- **Print**: Send to printer
- **Download PDF**: Save to device
- **WhatsApp Share**: Share via WhatsApp
- **Email**: Send via email (future)

---

## Engineering Calculators

### Available Calculators

#### 1. Conductor Resistance Calculator
**Purpose**: Calculate DC resistance of conductor

**Inputs**:
- Conductor diameter (mm)
- Length (meters)
- Material (Copper/Aluminium)

**Output**: Resistance in Ohms (Ω)

**Formula**: R = (ρ × L) / A
- ρ = Resistivity (Ω·mm²/m)
- L = Length (m)
- A = Cross-sectional area (mm²)

**Example**:
- Diameter: 1.5 mm
- Length: 1000 m
- Material: Copper
- Result: 9.74 Ω

#### 2. Voltage Drop Calculator
**Purpose**: Calculate voltage drop in cable

**Inputs**:
- Current (A)
- Length (meters)
- Resistance (Ω/km)

**Output**: Voltage drop in Volts (V)

**Formula**: V = I × R × L / 1000

**Example**:
- Current: 16 A
- Length: 100 m
- Resistance: 12.1 Ω/km
- Result: 19.36 V

#### 3. Cable Weight Calculator
**Purpose**: Calculate conductor weight per meter

**Inputs**:
- Conductor diameter (mm)
- Number of cores
- Material (Copper/Aluminium)

**Output**: Weight in kg/m

**Formula**: W = A × ρ × n / 1000
- A = Cross-sectional area (mm²)
- ρ = Density (g/cm³)
- n = Number of cores

**Example**:
- Diameter: 1.5 mm
- Cores: 3
- Material: Copper
- Result: 0.047 kg/m

#### 4. Current Carrying Capacity Calculator
**Purpose**: Calculate maximum current capacity

**Inputs**:
- Cross-sectional area (mm²)
- Installation method (Air/Ground)

**Output**: Current capacity in Amperes (A)

**Note**: Values based on BIS standards

### Using Calculators

1. Navigate to "🧮 Calculators" page
2. Select desired calculator from the grid
3. Enter all required values
4. Click "Calculate" button
5. View instant results
6. Use results in your test reports

---

## Equipment Calibration

### Adding Equipment

1. Go to "🔧 Equipment" page
2. Click "+ Add Equipment"
3. Fill in details:
   - Equipment name
   - Serial number
   - Calibration date
   - Next due date
   - Remarks
4. Click "Save Equipment"

### Calibration Management

The system automatically:
- Tracks calibration due dates
- Shows alerts 30 days before due
- Updates equipment status:
  - 🟢 **ACTIVE**: Current calibration
  - 🟡 **DUE**: Due within 30 days
  - 🔴 **OVERDUE**: Past due date

### Equipment Status Monitoring

View all equipment in a table with:
- Equipment name
- Serial number
- Last calibration date
- Next due date
- Current status

### Best Practices

- Calibrate equipment on time
- Maintain calibration certificates
- Update records immediately
- Set reminders for due dates
- Document any maintenance

---

## NCR Management

### Creating NCR (Non-Conformance Report)

1. Navigate to "⚠️ NCR" page
2. Click "+ New NCR"
3. Enter details:
   - NCR number
   - Related sample ID
   - Customer name
   - Issue description
   - Severity (Critical/Major/Minor)
   - Action taken
4. Save NCR

### NCR Severity Levels

- **Critical**: Major safety or quality issue
- **Major**: Significant deviation from standards
- **Minor**: Small deviation, easily correctable

### NCR Workflow

```
Issue Identified → NCR Created → 
Investigation → Action Taken → 
Verification → NCR Closed
```

### Tracking NCRs

Monitor all NCRs with:
- NCR number
- Customer
- Issue description
- Severity
- Status (Open/Closed)
- Action taken
- Closure date

---

## Registers

### Available Registers

1. **Sample Register**
   - All registered samples
   - Complete history
   - Status tracking

2. **Test Report Register**
   - All generated reports
   - PASS/FAIL statistics
   - Customer-wise reports

3. **Calibration Register**
   - Equipment calibration records
   - Due date tracking
   - Calibration certificates

4. **NCR Register**
   - Non-conformance reports
   - Action tracking
   - Closure status

5. **Raw Material Register**
   - Incoming material tests
   - Supplier performance
   - Acceptance/rejection data

6. **Finished Goods Register**
   - Finished product tests
   - Quality trends
   - Customer feedback

### Searching Registers

Search by:
- Customer name
- Cable type
- Cable size
- Batch number
- Drum number
- Sample number
- Report number
- Date range

---

## Settings

### Appearance

**Dark Mode**: Toggle between light and dark themes
- Better visibility in different lighting
- Reduced eye strain
- Professional appearance

### Company Information

Update:
- Company name
- Address
- Phone number
- Email address
- Logo (placeholder)

### Data Management

**Backup Data**:
- Download all data as JSON file
- Store backup safely
- Regular backups recommended

**Restore Data**:
- Upload previously saved backup
- Restore all records
- Merge with existing data

**Clear All Data**:
- Delete all records
- Reset to fresh state
- Use with caution!

---

## Offline Operation

### How It Works

HYPHEN QA LAB is a Progressive Web App (PWA) that works completely offline:

1. **First Load**: Downloads all necessary files
2. **Service Worker**: Caches application
3. **Local Storage**: Stores all data locally
4. **Offline Access**: Full functionality without internet

### Offline Features

✅ Register samples
✅ Conduct tests
✅ Generate reports
✅ Use calculators
✅ View all registers
✅ Manage equipment
✅ Create NCRs

### Data Synchronization

**Current Version**: All data stored locally
**Future Version**: Automatic sync when online

### Offline Indicators

The app works seamlessly offline. No special indicators needed.

---

## Best Practices

### Daily Operations

1. **Morning**
   - Check dashboard for pending samples
   - Review calibration due alerts
   - Plan testing schedule

2. **Testing**
   - Register samples promptly
   - Conduct tests systematically
   - Record results accurately
   - Generate reports immediately

3. **Evening**
   - Review day's statistics
   - Complete pending reports
   - Update equipment records
   - Backup data weekly

### Quality Assurance

- **Double Check**: Verify all measurements
- **Follow Standards**: Adhere to BIS requirements
- **Document Everything**: Add detailed remarks
- **Timely Reports**: Generate reports same day
- **Maintain Equipment**: Keep calibration current

### Data Management

- **Backup Weekly**: Download data backup every Friday
- **Organized Naming**: Use consistent sample numbering
- **Complete Information**: Fill all relevant fields
- **Regular Review**: Check old records periodically
- **Archive Reports**: Print important reports

### Equipment Care

- **Calibration Schedule**: Mark calendars for due dates
- **Preventive Maintenance**: Follow manufacturer guidelines
- **Clean Equipment**: Maintain testing equipment
- **Update Records**: Log all calibrations immediately
- **Store Certificates**: Keep calibration certificates safe

### Reporting Excellence

- **Professional Format**: Use standard templates
- **Clear Results**: PASS/FAIL clearly marked
- **Complete Data**: Include all required tests
- **Proper Review**: Get reports approved
- **Safe Storage**: Archive all reports

---

## Troubleshooting

### Common Issues

**Issue**: Data not saving
**Solution**: Check browser storage settings, clear some space

**Issue**: Calculator not working
**Solution**: Refresh page, check input values

**Issue**: Report not generating
**Solution**: Ensure all required fields are filled

**Issue**: Offline mode not working
**Solution**: Reload page once while online, then try offline

### Getting Help

For technical support:
- **Email**: support@hyphencable.com
- **Phone**: +91-XXXX-XXXXXX
- **Website**: www.hyphencable.com

---

## Keyboard Shortcuts

- **Alt + D**: Go to Dashboard
- **Alt + S**: Go to Samples
- **Alt + R**: Go to Reports
- **Alt + C**: Go to Calculators
- **Ctrl + /**: Toggle dark mode

---

## Conclusion

HYPHEN QA LAB is designed to streamline your laboratory operations, ensure BIS compliance, and maintain the highest quality standards. Use this manual as a reference guide for all features and functions.

**Remember**: Quality Beyond Standards

---

**HYPHEN CABLE INDUSTRIES PVT. LTD.**
**HYPHEN QA LAB v1.0**

© 2026 All Rights Reserved

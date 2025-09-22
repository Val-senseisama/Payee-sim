# Nigeria PAYE Calculator 2025

A professional, single-page web application for calculating monthly PAYE (Pay As You Earn) tax deductions and take-home pay for salaried workers in Nigeria using the official 2025 tax structure.

## Features

- **Accurate Tax Calculations**: Implements the official 2025 Nigerian tax structure
- **Professional UI**: Clean, modern interface designed for business use
- **Step-by-Step Breakdown**: Detailed explanation of all calculations
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Accessibility**: Full keyboard navigation and screen reader support
- **High Contrast Mode**: Toggle for better visibility
- **Copy Results**: Export calculation results to clipboard
- **No Dependencies**: Pure HTML, CSS, and JavaScript - no build tools required

## Tax Structure Implemented

### Consolidated Relief Allowance (CRA)
- Part A: `max(₦200,000, 1% of gross salary)`
- Part B: `20% of gross salary`
- Total CRA = Part A + Part B

### Statutory Deductions
- **Pension**: 8% of gross salary (employee portion)
- **NHF (National Housing Fund)**: 2.5% of gross salary
- **NHIS (National Health Insurance)**: ₦15,000/year or 1% of gross (user choice)

### Progressive Income Tax Bands
- **₦0 - ₦800,000**: 0%
- **₦800,001 - ₦2,400,000**: 10%
- **₦2,400,001 - ₦5,000,000**: 20%
- **Above ₦5,000,000**: 25%

## Usage

1. **Open the Calculator**: Simply open `index.html` in any modern web browser
2. **Enter Salary Details**: Input your monthly gross salary
3. **Adjust Settings**: Modify pension, NHF, and NHIS contributions if needed
4. **Calculate**: Click the "Calculate" button to see results
5. **Review Breakdown**: Examine the detailed step-by-step calculation
6. **Copy Results**: Use the copy button to export results

## Sample Calculations

### Case A: ₦350,000 Monthly Salary
- **Annual Gross**: ₦4,200,000
- **CRA**: ₦1,040,000 (₦200,000 + ₦840,000)
- **Total Deductions**: ₦1,496,000
- **Taxable Income**: ₦2,704,000
- **Annual Tax**: ₦220,800
- **Monthly Tax**: ₦18,400
- **Monthly Net**: ₦331,600

### Case B: ₦500,000 Monthly Salary
- **Annual Gross**: ₦6,000,000
- **CRA**: ₦1,400,000 (₦200,000 + ₦1,200,000)
- **Total Deductions**: ₦1,645,000
- **Taxable Income**: ₦4,355,000
- **Annual Tax**: ₦471,000
- **Monthly Tax**: ₦39,250
- **Monthly Net**: ₦460,750

## Technical Details

### Technologies Used
- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern styling with CSS custom properties
- **Vanilla JavaScript**: ES6+ features, no frameworks
- **Bootstrap 5**: CDN-based responsive grid system
- **Font Awesome**: CDN-based icons

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+



## Testing

The calculator has been tested with the official sample cases provided in the specification:

1. **Case A**: ₦350,000 monthly salary
2. **Case B**: ₦500,000 monthly salary

Results match the expected calculations within ±₦1 rounding tolerance.

## License

This project is open source and available under the MIT License.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Support

For issues or questions:
1. Check the browser console for any JavaScript errors
2. Ensure you're using a supported browser
3. Verify all input values are valid numbers
4. Try refreshing the page

## Changelog

### Version 1.0.0
- Initial release
- Complete 2025 tax structure implementation
- Professional UI design
- Full accessibility support
- Responsive design
- Copy results functionality

---

**Note**: This calculator is for informational purposes only. Always consult with a qualified tax professional for official tax advice.

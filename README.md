# Excel Comparison Tool

A client-side Excel comparison tool that runs entirely in the browser. Compare AX and GLIDER Excel files to find differences in tax and amount values.

## Features

- 🚀 **Client-side only** - No server required, runs in browser
- ⚡ **Fast processing** - Direct file processing without uploading
- 🔒 **Privacy focused** - Files never leave your computer
- 📊 **Comprehensive comparison** - Compares tax and amount values
- 📁 **Multiple sheets** - Supports AX GRN & RET vs GLIDER GRN & RET, AX SALE & RET vs GLIDER SALE & RET
- 💾 **Easy download** - Generates comparison results in Excel format

## How to Use

1. Select your AX Excel file
2. Select your GLIDER Excel file
3. Click "Compare Files"
4. Download the results (processed locally in your browser)

## Deployment

### Deploy on Vercel

1. Fork this repository or create your own
2. Go to [Vercel](https://vercel.com/)
3. Click "New Project" and connect to your GitHub repository
4. Vercel will automatically detect and deploy the site
5. Your Excel comparison tool will be live at the provided URL

### Local Development

1. Clone the repository
2. Open `index.html` in your browser directly (no server needed)
3. Or use a simple HTTP server like `npx serve .`

## Technical Details

- Uses SheetJS (xlsx) library for Excel processing
- Processes files entirely in the browser
- Preserves all original columns while adding comparison results
- Rounds differences to 2 decimal places
- Creates separate sheets for AX and GLIDER comparisons

## Security

- Files are processed entirely in your browser
- No data is sent to any server
- All computation happens locally on your machine

---

Deployed with ❤️ on Vercel
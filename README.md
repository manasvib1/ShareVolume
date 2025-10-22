# Carrier Global Stock Shares Web App

## Summary
This static web application fetches and displays the outstanding shares data for Carrier Global (CARR) from the SEC's XBRL API. It presents the maximum and minimum shares outstanding since 2020 in a visually appealing format, allowing users to query data for different companies using their CIK.

## Setup (Local)
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/carrier-global-stock-shares.git
   cd carrier-global-stock-shares
   ```
2. Open `index.html` in your preferred web browser.

## Usage
- The app displays the entity name, maximum, and minimum shares outstanding values.
- To fetch data for a different company, append `?CIK=XXXXXXXXXX` to the URL, replacing `XXXXXXXXXX` with the desired 10-digit CIK.

## Code Explanation
- **data.json**: Contains the entity name, maximum, and minimum shares outstanding values.
- **index.html**: The main HTML file that displays the data. It includes JavaScript to fetch data from the SEC API and dynamically update the page based on the provided CIK.
- **fetch()**: Used to retrieve data from the SEC endpoint, ensuring a descriptive User-Agent is set as per SEC guidelines.

## Deployment (GitHub Pages)
1. Push your code to GitHub.
2. Navigate to the repository settings.
3. Under the "Pages" section, select the branch to deploy from (usually `main`).
4. Access your deployed app at `https://yourusername.github.io/carrier-global-stock-shares`.

## License (MIT)
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
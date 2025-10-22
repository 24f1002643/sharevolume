# Company Shares Outstanding Dashboard

This is a single-page responsive web application built with HTML and Tailwind CSS, designed to display key financial data (Common Stock Shares Outstanding) for public companies listed with the U.S. Securities and Exchange Commission (SEC).

## Features

*   **Dynamic Data Fetching**: Retrieves company data directly from the SEC's XBRL API.
*   **Configurable CIK**: Supports fetching data for any specified CIK (Central Index Key) via URL parameters.
*   **Responsive Design**: Utilizes Tailwind CSS for a mobile-first, responsive user interface.
*   **Max/Min Shares**: Clearly highlights the highest and lowest recorded common stock shares outstanding for a company since fiscal year 2021.

## Getting Started

### Prerequisites

To run this application, you only need a modern web browser.

### Installation

1.  Save the `index.html` file to your local machine.
2.  Ensure `uid.txt` is in the same directory.

### Usage

1.  **Default View (Cardinal Health):**
    Open `index.html` in your web browser. By default, it will display data for Cardinal Health (CIK: 0000721371).

2.  **View Data for a Specific Company:**
    To view data for a different company, append a `CIK` query parameter to the URL. For example:
    `index.html?CIK=0001018724` (This would fetch data for Apple Inc., for example).

    The application will dynamically fetch and display the data without requiring a page reload.

## Data Source

All financial data is sourced from the U.S. Securities and Exchange Commission (SEC) XBRL API.

**Note on Proxy:** When a CIK is provided via URL parameters, the application uses a public CORS proxy (e.g., AllOrigins) to bypass potential cross-origin restrictions and adhere to SEC User-Agent guidelines implicitly through the proxy. For production environments, it is recommended to implement a dedicated backend proxy to handle SEC API requests.

## Development Notes

*   **Tailwind CSS**: The application uses the Tailwind CSS CDN for styling.
*   **JavaScript**: Vanilla JavaScript is used for fetching, processing, and rendering the data.
*   **User-Agent**: SEC API requests require a descriptive `User-Agent`. The application attempts to set this directly or relies on the proxy to handle it.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

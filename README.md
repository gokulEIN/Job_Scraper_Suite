# Job Scraper Suite

[![.NET](https://img.shields.io/badge/.NET-8.0-blue.svg)](https://dotnet.microsoft.com/download)
[![Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://www.microsoft.com/windows)

A powerful desktop application for automating job data extraction from multiple career portals. Save hours of manual job searching with automated scraping, proxy support, and CSV export.

# Features

- Multi-Platform Support : Currently supports Naukri.com, Workday, and Keka job portals
- Comprehensive Data Extraction : Captures job title, company name, experience requirements, salary, location, skills, job descriptions, and application URLs
- Proxy Support : Built-in proxy configuration for secure and unrestricted scraping
- Flexible Search Options : Configure multiple search queries with custom parameters
- CSV Export : Automatically exports results to organized CSV files for easy analysis
- Real-time Logging : Monitor scraping progress with detailed logs
- Fast & Efficient : Optimized asynchronous scraping for maximum speed

# Installation

Prerequisites
- Windows 10 or later
- [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (Download the latest version)

Steps
1. Download the latest release from the [Releases](https://github.com/gokulEIN/Job_Scraper_Suite/issues/releases) page
2. Extract the ZIP file to your desired location
3. Run `JobScraperApp.exe`
4. Start scraping!

# Usage

Workday Scraper
1. Navigate to the Workday Scraper tab
2. (Optional) Specify output directory (default: `/`)
3. (Optional) Enable proxy and enter proxy address
4. Click **Run** to start scraping

Keka Scraper
1. Navigate to the Keka Scraper tab
2. (Optional) Specify output CSV file path
3. (Optional) Configure proxy settings
4. Click Run Scraper

Naukri Scraper
1. Navigate to the Naukri Scraper tab
2. Enter job search criteria:
   - Job Title (e.g., "Software Engineer")
   - Results per page (10-100)
   - Experience level (0-10+ years)
   - Sort by (Date/Relevance)
   - Location (optional)
   - Max pages to scrape
3. Click Add Search to queue multiple searches
4. (Optional) Configure proxy if needed
5. Click Start Scraping

# Configuration

Output Configuration
- Workday : Creates `workday_jobs.csv` in specified directory
- Keka : Creates `keka_jobs.csv` in specified directory
- Naukri : Creates separate CSV files per search query (e.g., `Software_Engineer_Bangalore_jobs.csv`)

# CSV Structure

All exported CSV files include:
- Company Name
- Job Title
- Job Description
- Experience Requirements
- Salary Range (where available)
- Location
- Required Skills (where available)
- Posted Date
- Application URL

# Report Issues

Facing problems? [Open an issue](https://github.com/gokulEIN/Job_Scraper_Suite/issues) with:
- Error message or screenshot
- Steps to reproduce
- Your Windows version and .NET version

# Privacy & Ethics

- This tool is for "personal use only"
- Respect the terms of service of job portals
- Avoid excessive scraping that may overload servers
- Use proxy and rate limiting responsibly
- Do not redistribute scraped data commercially

⭐ Star this repository if you find it helpful!

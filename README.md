[Apartment List Scraper](https://apify.com/powerful_bachelor/apartment-list-scraper?fpr=data)

# 🏢 Apartment List Scraper

## Overview

The Apartment List Scraper is a tool designed to extract detailed information from apartment listings. This tool processes JSON data to provide a structured overview of each listing, making it easier to analyze and utilize the data for various applications.

## Key Features

- **📋 Extracts Comprehensive Listing Information**: The scraper captures a wide range of data points from each listing, ensuring you have all the necessary details at your fingertips.
- **🖼️ Image Handling**: Automatically generates URLs for listing images, making it easy to display them in your applications.

## Data Points

The following are the key data points extracted and displayed by the scraper:

- **🆔 Rental ID**: A unique identifier for each rental listing.
- **🏷️ Display Name**: The name of the listing as shown on the platform.
- **🖼️ First Photo**: The primary image of the listing, formatted as a URL.
- **📍 Formatted Address**: The complete address of the property.
- **📞 Contact Information**: Includes email and phone number for inquiries.
- **💲 Price Details**: Information on pricing and any special offers.
- **📊 Listing Status**: Indicates whether the listing is active, sponsored, or tourable.
- **🏊 Amenities**: Details on top, unit, and community amenities available.
- **📝 Description**: A brief overview of the property.
- **🖼️ All Photos**: A collection of all images associated with the listing, formatted as URLs.
and much more!

## Usage

To use the scraper, provide a list of URLs for the apartment listings you wish to process. The scraper will return a structured JSON object containing the data points listed above.

## Example Output

```
{
  "rentalId": "12345",
  "displayName": "Luxury Apartment",
  "firstPhoto": "https://res.cloudinary.com/apartmentlist/image/upload/c_fill,dpr_auto,f_auto,g_center,h_415,q_auto,w_640/photo_id.jpg",
  "formattedAddress": "123 Main St, Anytown, USA",
  "email": "contact@apartment.com",
  "phone": "123-456-7890",
  "showPrice": "$1500/month",
  "active": true,
  "topAmenities": ["Pool", "Gym", "Wi-Fi"],
  "description": "A beautiful luxury apartment in the heart of the city.",
  "allPhotos": [
    "https://res.cloudinary.com/apartmentlist/image/upload/c_fill,dpr_auto,f_auto,g_center,h_415,q_auto,w_640/photo1.jpg",
    "https://res.cloudinary.com/apartmentlist/image/upload/c_fill,dpr_auto,f_auto,g_center,h_415,q_auto,w_640/photo2.jpg"
  ]...
}
```

## Conclusion

The Apartment List Scraper is a powerful tool for extracting and organizing data from apartment listings. Whether you're building a real estate application or conducting market research, this scraper provides the detailed information you need.
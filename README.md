# Hotel Booking Analysis

## Project Overview

This project explores hotel booking data to understand booking patterns,
guest behaviour, cancellations, and differences between hotel types. The
Excel workbook includes the source booking data, a prepared analysis
table, PivotTables, and an analysis dashboard.

## Objectives

-   Compare booking activity between City Hotels and Resort Hotels.
-   Examine booking cancellations and cancellation patterns.
-   Explore lead time, length of stay, guest counts, and booking
    channels.
-   Review customer and booking characteristics such as meal
    preferences, country, market segment, and room type.
-   Present key performance indicators and summaries in an Excel
    dashboard.

## Workbook Contents

The Excel workbook contains four worksheets:

  -----------------------------------------------------------------------
  Worksheet                           Description
  ----------------------------------- -----------------------------------
  `hotel_bookings`                    Main booking dataset containing
                                      booking-level information.

  `Table1`                            Prepared analysis table with
                                      additional fields, including
                                      cancellation status, total stays,
                                      and total guests.

  `pivot table`                       PivotTable summaries used to
                                      compare booking measures and
                                      categories.

  `dashboard`                         Visual summary of selected key
                                      performance indicators and analysis
                                      results.
  -----------------------------------------------------------------------

## Dataset Details

The main `hotel_bookings` worksheet contains approximately **87,396
booking records** and 29 columns. Fields include:

-   **Hotel details:** `hotel`
-   **Cancellation:** `is_canceled`
-   **Booking timing:** `lead_time`, `arrival date`
-   **Length of stay:** `stays_in_weekend_nights`,
    `stays_in_week_nights`
-   **Guest information:** `adults`, `children`, `babies`
-   **Booking preferences:** `meal`, `reserved_room_type`,
    `assigned_room_type`
-   **Booking source:** `market_segment`, `distribution_channel`,
    `agent`, `company`
-   **Customer history:** `is_repeated_guest`, `previous_cancellations`,
    `previous_bookings_not_canceled`
-   **Other booking details:** `booking_changes`, `deposit_type`, and
    additional fields.

## Tools Used

-   Microsoft Excel
-   PivotTables
-   Excel charts and dashboard features
-   Data cleaning and preparation

## How to Use

1.  Download or clone this repository.
2.  Open the Excel workbook in Microsoft Excel.
3.  Review the `hotel_bookings` worksheet for the source data.
4.  Explore the `pivot table` worksheet for summarized analysis.
5.  Open the `dashboard` worksheet to view the visual report.

## Notes

-   The workbook includes both a main source-data sheet and a prepared
    analysis sheet. Check the relevant worksheet before using a field in
    further analysis.
-   Some fields may contain missing values or text placeholders. Review
    and clean these values before performing additional calculations.
-   The dashboard and PivotTable results describe the data included in
    this workbook.

## Project Purpose

This project demonstrates practical Excel skills for organizing hotel
booking data, summarizing business information, and communicating
findings through an interactive-style dashboard.

------------------------------------------------------------------------

**Project:** Hotel Booking Analysis\
**File:** `hotel_bookings.csv(4).xlsx`


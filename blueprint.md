
# Blueprint: Harvest Share App

## Overview

A mobile platform that allows users to share, give, sell, or trade their excess garden and orchard produce with people in their local community. The goal is to foster community, reduce food waste, and provide access to fresh, homegrown food.

## Style, Design, and Features

### V1 - Initial Implementation

#### **Design Concept: "Harvest Share"**
The design is intended to be earthy, organic, friendly, and community-focused.

*   **Color Palette:**
    *   **Primary:** Deep Forest Green (#2A5C2A)
    *   **Accents:** Leafy Green (#6FAE6F), Golden Yellow (#FFC107), Earthy Brown (#795548)
    *   **Background:** Warm Cream (#F5F5DC) with a subtle noise texture.
*   **Typography (from `google_fonts`):**
    *   **Headings:** `Nunito` - friendly and rounded.
    *   **Body:** `Open Sans` - clean and readable.
*   **Iconography:**
    *   Simple, clean, line-art style icons.
    *   Navigation: `home`, `add_circle_outline`, `chat_bubble_outline`.
    *   Content: `location_on`, `shopping_bag`, etc.
*   **Layout & Components:**
    *   **Card-Based UI:** Listings are presented in cards with soft, multi-layered drop shadows for a "lifted" feel.
    *   **Bottom Navigation Bar:** For easy access to core sections.
    *   **Buttons:** Interactive elements will have a subtle "glow" effect.

#### **Core Features (V1):**

*   **Authentication:** Sign Up/Log In (Email + Password, Google).
*   **Location Services:** Capture user's location during signup for proximity-based sorting.
*   **Home Feed:** A proximity-sorted list of produce listings.
*   **Create Listing:** A single-screen form to add a new produce offer with a photo, title, description, and quantity. All items are initially marked as "Free".
*   **Listing Detail Screen:** Shows listing information and a "Message User" button.
*   **Basic Messaging:** A real-time chat between the provider and the receiver to coordinate pickup.

## Current Plan

*   **Task:** Implement the core visual theme for the application.
*   **Steps:**
    1.  Add `google_fonts` and `provider` packages to `pubspec.yaml`.
    2.  Create a `ThemeProvider` to manage light/dark modes, although we will start by focusing on the light theme.
    3.  Define the `ThemeData` for both light and dark modes in `lib/main.dart`, incorporating the "Harvest Share" color palette and typography.
    4.  Structure the main app widget to use the theme and a basic `Scaffold` with a bottom navigation bar placeholder.

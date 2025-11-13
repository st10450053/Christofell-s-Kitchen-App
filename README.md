"# Christofell-s-Kitchen-App" 
# Recipe App - Final Portfolio of Evidence (PoE) Submission

This application implements a menu display and management system built with React Native.

## 🚀 New Features Implemented (Since Part 2)

The following features were added to meet the final submission requirements:

### Feature 1: Home Screen Analytics
* **Requirement:** The home screen must display the average price of the menu items broken down into the different courses.
* **Implementation:** A `useMenuAnalytics` custom hook was created to calculate the average price for each course (Starter, Main, Dessert, etc.). This data is displayed prominently above the menu list on the `HomeScreen`.

### Feature 2 & 3: Menu Management Screen for Chef
* **Requirement:** Move the adding of menu items to a separate, dedicated screen. The home page must still show the complete menu. Added items must be saved in an array, and the Chef must be able to remove items.
* **Implementation:**
    * A new screen, `ChefScreen`, was created for menu management.
    * The 👩‍🍳 button on `HomeScreen` now navigates directly to `ChefScreen`.
    * `ChefScreen` includes input forms for adding new items (Name, Price, Course, Image URL) and logic to use the `setDishes` context function to update the global array.
    * The screen displays all current items and includes a dedicated 'Remove' button for deletion functionality.

### Feature 4: Guest Filter Screen
* **Requirement:** A separate page on the app that allows the guest to filter by course.
* **Implementation:**
    * A new screen, `CourseScreen`, was created.
    * Tapping an item on the `HomeScreen` now navigates to `CourseScreen`, passing the item's `course` as a parameter.
    * `CourseScreen` filters the global `dishes` array to display only the items matching the selected course.

---

## 🏗️ Refactoring Changelog

To improve the code's readability, maintainability, and modularity (using multiple files and functions), the following refactoring steps were taken:

| Category | Component/File | Change Implemented | Rationale |
| :--- | :--- | :--- | :--- |
| **Code Modularity** | `HomeScreen.js`, `ChefScreen.js`, `CourseScreen.js` | All component-specific styles were extracted into dedicated `styles/` files (e.g., `styles/HomeStyles.js`). | Separates presentation logic from business logic, improving readability and maintainability. |
| **Function Isolation** | New file: `utils/useMenuAnalytics.js` | The complex logic for calculating average prices per course was moved into a custom React Hook (`useMenuAnalytics`). | Encapsulates reusable analytic functionality, cleans up the `HomeScreen.js` component, and simplifies testing. |
| **Data Integrity** | `ChefScreen.js` | Implemented `uuidv4` to ensure every new dish added has a unique ID, preventing key errors in lists. | Guarantees uniqueness for data stored in the `dishes` array, which is necessary for React's `keyExtractor`. |"# Christofell-s-Kitchen-App-POE" 

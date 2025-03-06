# Sometimes we wait for an item to go on sale, but checking the price repeatedly over time can be tedious. This project helps you track item prices and notifies you when they drop!

# User Story: Get notified when an item gets cheaper
As a user, I want to track items, and when their price drops, I want to be notified.

# Acceptance Criteria
* The system should allow users to add items they want to track.
* The system should display a list of tracked items.
* The system should periodically check the prices of tracked items.
* If the price of a tracked item drops, the system should notify the user.
* Users should be able to remove items from their tracking list.
* Notifications should be sent via email, SMS, or in-app alerts.
* The system should store the user's tracked items and their price history.

# Use Case: Track item price drops
## Primary Actor: User (logged in)
## Main Flow:
1. If the user is not logged in, the system redirects them to the login page.
2. The user clicks "Add Item" and fills in the item details.
3. The system adds the item and periodically checks its price.
4. When the price drops, the system sends a notification.
5. Once the notification is sent, the tracking for that item is considered complete.
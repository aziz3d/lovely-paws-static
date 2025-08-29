# Lovely Paws - Animal Rescue Website

This is a simple, static website for an animal rescue organization called "Lovely Paws". The website is designed to be a welcoming and informative platform for potential adopters, donors, and volunteers.

## Features

The website consists of the following pages:

- **Home:**

  - A prominent hero section with a call to action to "Adopt Now" or "Donate Now".
  - A brief introduction to the "Lovely Paws" organization.
  - A section for "Featured Friends" that dynamically loads the first three animals from the `js/data.js` file.
  - Quick links to the "Adopt a Pet", "Donate", and "Volunteer" sections.

- **Adopt:**

  - A gallery of all adoptable animals, dynamically loaded from `js/data.js`.
  - A filtering option to view animals by type (All, Dog, Cat, Other).
  - Each animal card displays the animal's image, name, age, and breed, with an "Adopt Me" button.

- **About:**

  - Detailed information about the "Lovely Paws" organization and its mission.
  - A "Meet Our Team" section with photos and titles of key personnel.
  - "Success Stories" showcasing animals that have been successfully rehomed.

- **Get Involved:**

  - Information on how to support the organization through donations, volunteering, or fostering.
  - Each section has a call-to-action button.

- **Contact:**
  - A contact form for users to send messages. The form includes validation for name, email, and message fields.
  - The organization's location, email address, and phone number.
  - An embedded Google Maps iframe showing the organization's location.

## Technical Details

- The website is built using HTML, CSS, and vanilla JavaScript.
- Animal data is stored in a simple array of objects in the `js/data.js` file.
- The `js/script.js` file contains the logic for:
  - The mobile navigation menu (burger menu).
  - Dynamically loading animal data on the "Home" and "Adopt" pages.
  - Client-side validation for the contact form.
- The website is responsive and should work on various screen sizes.

## How to Use

1.  Clone or download the repository.
2.  Open the `index.html` file in your web browser to view the website.
3.  Navigate through the different pages using the navigation bar.
4.  On the "Adopt" page, use the filter to see different types of animals.
5.  On the "Contact" page, fill out the form to send a message.

## Developer

This website was developed by Aziz Khan. You can reach me at sunrise300@gmail.com.

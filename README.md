# Postly: A Modern Blog Website

This is a full-stack blogging platform built with React, Vite, and Appwrite. It allows users to create, read, update, and delete blog posts. The application features user authentication, a rich text editor for creating posts, and a responsive design.

---

## Key Features

* **User Authentication:** Secure user registration and login functionality allows users to create and manage their own accounts.
* **Create and Manage Posts:** Users can create new blog posts using a rich text editor, and then edit or delete their existing posts.
* **My Posts:** A dedicated section for users to view and manage all of their own posts.
* **Featured Images:** Users can upload a featured image for each post, which is displayed on the post's page and on the home page.
* **Rich Text Editor:** A powerful and intuitive rich text editor (RTE) allows for easy formatting of blog posts.
* **Responsive Design:** The application is fully responsive and works seamlessly on all devices, from desktops to mobile phones.

## Tech Stack

* **Frontend:**
    * **React:** A popular JavaScript library for building user interfaces.
    * **React Router:** For handling routing within the application.
    * **Redux Toolkit:** For efficient state management.
    * **Tailwind CSS:** A utility-first CSS framework for rapid UI development.
    * **TinyMCE:** A flexible and powerful rich text editor.
* **Backend:**
    * **Appwrite:** A secure, open-source backend platform that provides authentication, database, and storage services.
* **Build Tool:**
    * **Vite:** A next-generation frontend tooling that provides a faster and leaner development experience.

## Project Structure

The project follows a well-organized structure, with separate folders for components, pages, services, and assets. This modular approach makes the codebase easy to understand, maintain, and scale.

* **`src/`**: Contains the main source code of the application.
    * **`components/`**: Reusable UI components like `Header`, `Footer`, `Button`, etc.
    * **`pages/`**: The main pages of the application, such as `Home`, `Login`, `Signup`, etc.
    * **`appwrite/`**: Appwrite configuration and services for authentication, database, and storage.
    * **`store/`**: Redux Toolkit store and slices for state management.
    * **`assets/`**: Images, logos, and other static assets.


## Key Components

* **App.jsx**: The main component that sets up the application's layout and routing.
* **Header.jsx**: The navigation bar at the top of the page.
* **Footer.jsx**: The footer at the bottom of the page.
* **Login.jsx** and **Signup.jsx**: Components for user authentication.
* **PostForm.jsx**: The form for creating and editing blog posts, which includes the TinyMCE rich text editor.
* **PostCard.jsx**: The component for displaying a single blog post in a list.
  
## Conclusion

Postly is a powerful and flexible blog application that provides a great user experience for both readers and writers. Its modern tech stack and well-structured codebase make it a great starting point for building your own blog or content-sharing platform.


## Table of Contents

- [What is Devise](#what-is-devise)
- [Features](#features)
- [Installation](#installation)
- [Generate basic registration and login page](#generate-basic-registration-and-login-page)
- [License](#license)
- [Usage](#usage)


## What is Devise: 
Devise is a popular Ruby on Rails gem for handling user authentication and user management. It provides a set of ready-to-use components and helpers for common authentication and authorization tasks.
For instance, in the context of our project, we are using Devise to facilitate user registration and login procedures. Furthermore, we can leverage Devise to define and manage user access to various resources within the application.

## Installation
Prerequisite: assuming you have a Ruby on Rails application.

1. Add this to the GemFile 

    `gem 'devise'`
2. Run this command to install Devise 

    `bundle install`
3. Run this command to initialize Devise 

    `rails generate devise:install`

    _Note: You may have to modify `gem 'pg' `to `gem 'pg', '1.5.4'`in your GemFile if you are getting an error _
4. Set up default settings. These are all optional but good to have
 
   The previous command will generate some suggestions for setting on your terminal 
   
   We will use that suggestion to set up. For this project, you will have to do the following 
   
    a. Add the following to this file:  `config/environments/development.rb`

            `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`

      <details>
            <summary>Why do we need this?</summary>

            There are many reasons but one of them is: 

            **Password Reset and Confirmation Emails:** 

            Devise sends out emails for actions like password reset and account confirmation. These emails contain links back to your application, such as links to reset passwords or confirm email addresses. The default_url_options setting specifies the host and port to use in these URLs. Without this configuration, the URLs in the emails would likely be incorrect or incomplete, making it impossible for users to complete these actions.
      
            If you don't want to use email confirmation as part of the user registration process in your Ruby on Rails application, you can certainly skip configuring the config.action_mailer.default_url_options as mentioned earlier.

            However, it's important to understand the implications of not using email confirmation:

            Security Considerations: Email confirmation is a common security measure to ensure that the person registering the account has access to the provided email address. By omitting this step, you might be making it easier for users to create accounts with potentially fake or invalid email addresses.    
      </details>

    b. Add flash message templates
    
      Add the following to your file 
      `app/views/layouts/application.html.erb`

      ```html
      <body>
      <p class="notice"><%= notice %></p>
      <p class="alert"><%= alert %></p>
      <%= yield %>
      </body>
     ```

      <details>
            <summary>Why do we need this?</summary>

            We can use "notice" and "alert" flash messages to communicate with users. These flash messages are typically displayed after actions such as signing in, signing out, registering, or updating account information.

            For example, after a successful sign-in, Devise might set a "notice" flash message like this:

            `flash[:notice] = "Signed in successfully."`

            And after a failed sign-in attempt, it might set an "alert" flash message like this:

            flash[:alert] = "Invalid email or password."
      </details>

## Usage
1. Run bundle

    ` bundle install`

2. Database Setup:

    Team members will need to run database migrations to create the necessary database tables for Devise. They can do this by running:


    `rails db:migrate`

## Generate basic registration and login page 
https://mtm.dev/add-fields-devise-registration

https://dev.to/kevinluo201/how-to-setup-very-basic-devise-in-rails-7-55ia

https://stackoverflow.com/questions/42572124/adding-custom-parameters-to-devise-registration-unpermitted-parameters
## Installation + setup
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

## Creating Login and signup page 

1. Create User model 
   `rails generate devise User`

   It will

      + create app/models/user.rb
      + create db/migrate/2023xxxxxxxxx_devise_create_users.rb
      + insert devise_for :users into config/routes.rb
  
      <details>
      <summary>Difference between model User and devise User</summary> 
      In a typical Ruby on Rails application, a "Model User" and a "Devise User" both represent users of the application, but they differ in their implementation and purpose. A "Model User" usually refers to a user model that you define and create manually within your Rails application. You design its attributes and define its behavior, often from scratch, to suit the specific needs of your application. On the other hand, a "Devise User" refers to a user model generated and managed by the Devise gem, a widely-used authentication solution for Rails. Devise automates much of the user management process, providing authentication-related features such as user registration, sign-in, password reset, and session management, which can be customized and extended to fit your application's requirements. The main difference lies in the development approach: "Model User" is a user model you build yourself, while "Devise User" is a user model generated and managed by the Devise gem, saving development time and effort for common authentication tasks.
      </details>
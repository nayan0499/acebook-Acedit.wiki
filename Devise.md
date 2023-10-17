## Table of Contents

- [What is Devise](#what-is-devise)
- [Installation](#installation)
- [Generate basic registration and login page](#generate-basic-registration-and-login-page)
- [Customizing Devise for Our Project](#customizing-devise-for-our-project)
  - [Customizing User Registration form](#customizing-user-registration-form)
  - [Customizing Devise Routes](#customizing-devise-routes)
  - [Customizing Sign-Up Page Validation](#customizing-sign-up-page-validation)
  - [Customizing Root Paths for Authorized and Unauthorized Users](https://github.com/nayan0499/acebook-Acedit/wiki/Devise/_edit#customizing-root-paths-for-authorized-and-unauthorized-users)
[Restricting Access to resources for Unauthorized Users](https://github.com/nayan0499/acebook-Acedit/wiki/Devise/_edit#restricting-access-to-resources-for-unauthorized-users)
  - [Error handling at the frontend](https://github.com/nayan0499/acebook-Acedit/wiki/Devise/_edit#error-handling-at-the-frontend)
- [Usage](#usage)
- [Resources](#resources)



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

1. Create a User model 

`rails generate devise User`

2. Apply changes to the database schema 

`rails db:migrate`

3. A login and sign-up page is generated

## Customizing Devise for Our Project

Our sign up page needed a username field so we needed to first modify our User model. 

### Customizing User Registration form 

1. Add username field 

`rails g migration AddUsernameToUsers username:string`

2. Apply changes to the database 

`rails db:migrate`

3. Modify the controller

* We manually created a new controller file at '_app/controllers/registrations_controller.rb_' to override the sign_up_params method 

```ruby
class RegistrationsController < Devise::RegistrationsController
  private
    def sign_up_params
      params.require(:user).permit(:email, :password, :name)
    end
end
```

* We added this to application_controller.erb 

```ruby 
class ApplicationController < ActionController::Base

  before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:username])
  end

end
```
* Without this customization, Devise's strong parameter protection would prevent any parameters other than the default ones from being passed. 

* By using devise_parameter_sanitizer.permit, you're telling Devise to permit the :username parameter during the sign-up process, allowing it to be submitted and saved to the database.

<details>
  <summary>Why did we create a custom controller instead of modifying the original controller from Devise</summary>
  
  * Maintainability: By creating a separate controller, you keep your custom code separate from the Devise-generated code. This makes it easier to manage and maintain your customizations.

   * Compatibility: If you need to update Devise in the future, it's less likely that your customizations will conflict with Devise's updates.
  
</details>

4. Generate default views from Devise 

`rails generate devise:views`

5. Modify view 

* Added a new field to  _app/views/devise/registrations/new.html.erb._ which was generated by the previous step 

```html 
<div class="field">
  <%= f.label :name %>
  <%= f.text_field :name %>
</div>
```

### Customizing Devise Routes

I the 'config/routes.rb' we changed our signup page from 'users/sign_up' -> '/sign_up' and login page from 'users/sign_in' -> '/sign_in' 

```ruby 

 devise_scope :user do
    get 'sign_in', to: 'devise/sessions#new'
    get "sign_up" => "devise/registrations#new" # 
  end
```

<details> 
<summary> Explanation </summary>


   So, when a user accesses "/sign_in" in your application, they will see the sign-in form as if they had accessed "/users/sign_in." 


   devise_scope :user do: This line defines a scope for Devise routes specifically for the "User" model. It tells Devise that the following route configuration is related to user authentication.


    get 'sign_in', to: 'devise/sessions#new': This line creates a custom route for signing in. It uses the HTTP GET method and maps the URL path "/sign_in" to the "new" action in the "devise/sessions" controller. In other words, it specifies that when a user accesses "/sign_in," it should render the sign-in form.</details>
</details>

## Customizing Sign-Up Page Validation 
Some validation are already there by default by Devise for instance checking whether the email has already been registered, the email contains '@', or password length of min 6. 

What we added:

* Email must contain . at the end of the email
* Password must be a length of 6-10 characters 
* Username must be unique 

We made changes to email and password validation by modify the code at `config/initializers/devise.rb `

`config.email_regexp = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i`
`config.password_length = 6..10`

As the username was something we added, we had to modify the User model 

```ruby 

class User < ApplicationRecord
 ....
  validates :username, presence: true, uniqueness: { case_sensitive: false }
 ....
 
end
```
### Customizing Root Paths for Authorized and Unauthorized Users

What we needed to do: 
* The root page for authorized user must be '/posts' 
* The root page for unauthorized user must be '/' 

We added this to config/routes.rb 

`authenticated :user do
    root to: 'posts#index', as: :authenticated_root
  end
`

### Restricting Access to resources for Unauthorized Users

What we needed to do: 
* Unauthorized user must not be able to access '/posts/*'

```ruby 
class PostsController < ApplicationController
  before_action :authenticate_user!
...
end 
```

### Error handling at the frontend 

This is something provided by Devise and we didn't make any changes to it 


### Resources 
https://mtm.dev/add-fields-devise-registration

https://dev.to/kevinluo201/how-to-setup-very-basic-devise-in-rails-7-55ia

https://stackoverflow.com/questions/42572124/adding-custom-parameters-to-devise-registration-unpermitted-parameters
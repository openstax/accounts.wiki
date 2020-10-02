# Login Flow

There are two main ways to log in to Accounts, using a social network or using an email and password.

# Email and password login
Using the email address that a user types in, we search for "verified" email addresses and from that we get the matching User accounts.

```
ContactInfo.verified.where(value: email).preload(:user).tap do |matches|
   return matches.map(&:user) if matches.any?
end
```

Then, in order to check the password that the user typed in, we basically use the gem `bcrypt`. `bcrypt` provides a secure way to store and then check for correct passwords. `bcrypt` defines an `authenticate` method on the `Identity` model, and all you need to provide is the user's id and the password, like so: 

```Identity.authenticate({ user_id: user&.id }, login_form_params.password)```
 

# Social Login


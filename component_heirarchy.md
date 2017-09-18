#Component Hierarchy

##Functional Compnent Hierarchy

* Root
  - App
    + NavBar
    + MainContent
    + Footer

##NavBar
* navBar
  - Components
    + homeButton
    + siteNav
    + Confition: current_user not null
      - welcomeMessage
        + state: auth[:current_user]
      - dropdownMenuButton
      - dropdownMenu
        + dropdownMenuItem
    + Condition: else
      - demoLoginButton
      - signUpButton
      - signInButton


##MainContent
* 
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
        + dropdownMenu
          - dropdownMenuItem
    + Condition: else
      - demoLoginButton
      - signUpButton
      - signInButton


##MainContent
* landingPage
  - Components
    + landingSplash
      - splashImage
      - signUpButton
      - homePageButton
    + featurePreview
      - featurePreviewItem
    + signUpButton
    + homePageButton
* homePage
  - Components
    + listContentBox
      - deckListBox
        + deckListItem
      - newsListBox
        + newsListItem
* deckView
  - Components
    + deckViewBox
      - deckViewHeader
      - deckViewBody
        + deckViewList
          - deckViewListHeader
          - deckViewListItem
    + deckCommentsBox
      - deckCommentsHeader
        + deckCommentCreateButton
      - deckCommentBox
        + deckCommentBody
        + deckCommentMeta
          - deckCommentFooter
            + deckCommentReplyButton
            + deckCommentReportButton
          - deckCommentBox (nested for replies)
    + deckCommentForm
* deckEditor
  - Components
    + editorSearchResult
      - searchResultList
        + searchResultListItem
      - cardImageView
      - editorCardAddButton
    + editorDeckInfoForm
    + editorCardSearchForm
    + editorDeckView
      - editorDeckViewColumn
        + editorDeckViewCard
          - popupCardView
* cardSearch
  - Components
    + cardSearchForm
    + cardSearchResults
      - cardImageView
      - searchResultList
        + searchResultListItem
      - cardDetailView
* signUp
  - Components
    + signUpBox
      - signUpForm
        + signUpErrors
* signIn
  - Components
    + signInBox
      - signInForm
        + signInErrors

##Footer
* footer
  - Components
    + learnMoreButton

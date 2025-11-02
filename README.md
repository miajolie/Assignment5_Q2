How/Where I used AI:
AI was useful for syntax verification and confirming patterns I'd already implemented.
When I asked about animated transitions, AI provided the slideInHorizontally and fadeIn combination which I then customized. 
For ViewModel state management with StateFlow, AI confirmed my approach of using collectAsStateWithLifecycle() was correct. 
AI also helped me understand that saveState and restoreState work together as a pair.

Where AI misunderstood navigation:
It suggested using restoreState = true without saveState = true in the popUpTo block, which doesn't work. 
I learned through experimentation that these must be used together. When I asked AI about animated transitions, 
it provided overly complex examples with custom animations that didn't compile - I simplified to the working version through trial and error.

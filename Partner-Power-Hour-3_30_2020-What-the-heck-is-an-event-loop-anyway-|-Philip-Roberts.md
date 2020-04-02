[What the heck is the event loop anyway? | Philip Roberts | JSConf EU](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

1. Who was the speaker(s) and what company or companies were they from? What was the topic of the talk?
  - Philip Roberts works at &yet - dev shop product company
  - What are event loops in the browser
2. Share 1 or 2 ways the speaker’s information will change your approach to your career transition.
  - I'm interested in learning more about a browsers' web apis. 
3. Do you have any other key take-aways, or observations about this Partner Power Hour?
  - Nice fluid ui means don't block the call stack
  - If a task is in the event loops' task queue it is pushed to the stack when the stack is empty

- the call stack, javascript has a single callstack
    - there is a main()
  - blocking - async
  - Nice fluid ui means don't block the call stack
  - Async callbacks
  - Concurrency and the Event Loop
    - the browser is more than just the javascript runtime
    - the stack and webapis (c++ apis for node) and the event loop other areas that things run
      - If a task is in the event loops' task queue it is pushed to the stack when the stack is empty
      - To defer a task until the stack is clear you use setTimeout 0 to do it
      - Async calls webapis 
    - callbacks can be any function that another function calls
    - there is a render queue, it is blocked if there is anything in the stack but it is given priority over the callback queue
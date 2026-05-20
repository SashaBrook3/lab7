Sasha Terry

1) Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.
Within a Github action that runs whenever code is pushed. That way everyone has the same quality checks which ensures consistency and prevents unstable code from being merged. Running tests after all development is completed makes it difficult to find and fix bugs.

2) Would you use an end to end test to check if a function is returning the correct output? (yes/no)
No, a unit test would make more sense for this since its easier to verify logic. E2E tests are more for verifying the application worklfow works correctly from the user perspective.

3) What is the difference between navigation and snapshot mode?
Navigation mode analyzes a page from the initial load through the full user navigation experience, measuring metrics like load time and rendering performance. Snapshot mode analyzes the page in its current state without reloading it, mainly focusing on accessibility and best practices.

4) Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.
Reduce unused JavaScript to improve performance and lower Total Blocking Time, add a lang attribute to the <html> element to improve accessibility, and add a meta description to improve SEO.







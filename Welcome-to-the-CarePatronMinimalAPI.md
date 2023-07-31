## This API project is made by Carepatron to assess their candidates in backend skills. I as a candidate made changes on /api only.

## Below are the results based on the given requirements
### 1. Create a client

![Test01 - Create](https://github.com/ofludyajc/CarePatronMinimalAPI/assets/57570668/240cb7a8-fce7-4480-9045-2f2dabd5d608)

-- Added clients

![Test02 - GetAll](https://github.com/ofludyajc/CarePatronMinimalAPI/assets/57570668/2379c835-5f4f-4491-b7c9-2df46ec9e49d)

### 2. Edit a client

![Test03 - Update](https://github.com/ofludyajc/CarePatronMinimalAPI/assets/57570668/d20d5041-43da-415b-935d-a99b253f32c6)

### 3. Search for a client

![Test04 - Search](https://github.com/ofludyajc/CarePatronMinimalAPI/assets/57570668/838fcdad-afd4-4321-b203-71cce0071578)

* Searching in the "search field" should filter the list of clients by their first or last name
* Example: John Stevens and Steven Smith should both show up if a user searches "steven"
* Example: John Stevens should show up if a user searches "john"


## Things to think about
**1. Can this submission's code architecture easily scale to a codebase with 20 developers?** - Yes, though the architecture of the codebase itself can still have many improvements to scale with 20 developers accessing. Improvements such as the implementation of dependency injection and layering architecture, as this will help break down the layers to work on not just in one "Repositories" folder. 

V.2 - Yes, as I restructured the codebase by breaking down the repository into several layers this will be easily accessible by even more than 20 developers. And this will help easily upgrade and add more services, maintain the codebase by many developers, and debug the whole project.

**2. How can you ensure data integrity?** - Data integrity comes with the best development of the database diagram. This means that the database is in its most normalized form, using the right keys and constraints, and proper table relationships. Other practices to ensure data integrity is adding validations to make sure that the input data is in the correct format and useful.

**3. How can you ensure the API behaves as you intend it to?** - For me, it comes down to experience and knowledge together with following the usage of your techniques, technologies, and frameworks properly all APIs will behave as I intended to. Making the appropriate codebase architecture down to naming conventions to be uniform and avoid confusion, definitely secures my APIs to behave as I intended to.

V.2 - Applying the best-fit practices helps predefined the API's output.

**4. How can you improve the performance of this?** - Create additional practices or techniques to handle bigger data. Implementing caching instead of in-memory db, removing the 10-second delay in sending emails, adding pagination accordingly and such.

## Include any notes you think are relevant 
- Technical notes are added in the code itself,

**If time wasn't a constraint what else would you have done?** - Given a better position to work on this, I will implement dependency injection and add layering structure for any potential upgrades. I will also add a caching method to replace the in-memory database to improve performance.

**How was this test overall? I.e too hard, too easy, how long it took, etc** - It is relatively easy given the experience, techniques, and knowledge I have. The main challenge I faced was implementing this project as minimal API as this was my first time using it. Overall it still took me 3 hours to complete. 30 mins review and understand code, 1 hour to study and test minimal API, 1 hour to do the requirements and do some testing and another 30 minutes to create notes and such.

v.2 - Added another hour to reconstruct the codebase.

## Candidate Comment
This test is great as I'm able to learn a new technique such as MinimalAPI to develop a project. the only thing I left out based on the requirements is the one mentioning (using the mock repositories provided) which I don't particularly understand.

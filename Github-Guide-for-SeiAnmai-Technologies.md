# Github Guide for SeiAnmai

In today's technological landscape, utilizing version control systems like GitHub is not only beneficial, but also essential for maintaining a streamlined workflow, particularly in a startup environment where adaptability and efficiency are key. This tutorial is crucial for establishing a disciplined approach to software development within our company, SeiAnmai-Tech.

Adhering to this GitHub workflow ensures that our codebase remains organized, and changes made by different team members are integrated smoothly, reducing the risk of conflicts. By having team members work on separate branches, we allow for simultaneous development without stepping on each other's toes. The pull request system provides a platform for code review, improving the overall quality of our code and fostering a culture of shared responsibility and learning.

Moreover, proper documentation in the README file makes it easier for new members to understand the project, for existing members to recall why and how decisions were made, and for stakeholders to comprehend the project's structure and functionality.

Adopting this workflow is a strategic move towards building robust, high-quality software and encouraging a culture of collaboration and continuous learning within our organization. By adhering to these guidelines, we can ensure a more productive, efficient, and error-free development process.

1. **Creating a New Repository under the Organization**
    - Open GitHub in your browser and sign in to your account.
    - Click on the '+' icon in the upper right corner, next to your profile picture.
    - Select 'New repository'.
    - At the top of the page, click the account dropdown, then select the organization `SeiAnmai-Tech` where you want to create the repository.
    - Give your repository a name. You can also provide a description.
    - Choose the visibility of your repo - "Public" or "Private".
    - Initialize this repository with a README. Check this box if you want to start writing your project documentation right away.
    - Click on `Create repository`.
2. **Creating a New Branch**
    
    The following steps are for team members to create a new branch, make changes, commit, and push to their branch:
    
    - First, clone the repository on your local system. Open terminal (or Git Bash if on Windows), navigate to your working directory and run:
        
        ```
        git clone <repository-url>
        
        ```
        
    - Move to the cloned repository:
        
        ```
        cd <repository-name>
        
        ```
        
    - Create a new branch with the command:
        
        ```
        git checkout -b <branch-name>
        
        ```
        
3. **Making Changes and Committing**
    - Make the necessary changes in the code or files.
    - Stage your changes:
        
        ```
        git add .
        
        ```
        
    - Commit your changes:
        
        ```
        git commit -m "Your descriptive commit message"
        
        ```
        
4. **Pushing Changes to GitHub**
    - Push your changes to your branch on GitHub:
        
        ```
        git push origin <branch-name>
        
        ```
        
5. **Creating a Pull Request**
    - Go to the GitHub website.
    - Navigate to your branch on the repository.
    - Click 'New pull request'.
    - Ensure the base branch is 'main' and compare branch is your branch.
    - Add a title and description to your pull request.
    - Click 'Create pull request'.
6. **Review and Merge the Pull Request**
    
    As the founder, you can review the changes made in the pull request. If they're satisfactory, you can merge the changes:
    
    - Navigate to 'Pull requests' in your repository.
    - Click on the pull request you want to review.
    - Review the changes. You can comment on lines or the entire pull request if necessary.
    - Click on 'Merge pull request' if you're satisfied with the changes.
    - Confirm the merge.
    - Delete the branch after merge if it's not needed.
7. **Writing Documentation in README**
    - README files are written in Markdown. Here's a [[cheat sheet](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf) for reference.
    - You can edit the README file by clicking on it and then clicking on the pencil icon (edit this file).
    - Write a brief description of your project, prerequisites, installation steps, usage, and any other necessary details. You can also include images, badges, etc.
    - After you're done, write a commit message at the bottom of
    
    After you're done, write a commit message at the bottom of the page and click 'Commit changes'.
    
    That's it. These are the steps for managing a GitHub repository within an organization. Just to remember:
    
    - Always keep your main branch clean and deployable. All development should happen on separate branches.
    - Always create a new branch for each new feature or bugfix.
    - Always review the changes thoroughly before merging a pull request. This ensures the quality of the code and helps prevent bugs and issues.
    
    I hope this tutorial helps your team get started with GitHub. Happy coding!
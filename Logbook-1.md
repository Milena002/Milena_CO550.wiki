# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

## Answers:

1. Git is a free and open-source distributed version control system, which was designed to handle small and very large projects.
2. * Commit - this command is used to save your changes to the local repository.
   * Push - this command is used to upload local repository content to a remote repository.
   * Pull - used to fetch and download content from a remote repository and immediately update the local repository to match that content.
3. The git clone command is used to create a copy of a specific repository or branch within a repository.
4. Git branching allows developers to diverge from the production version of code to fix a bug or add a feature.
5. A pull request is an event in Git where a contributor asks a maintainer of a Git repository to review code they want to merge into a project.
6.  An Issue in Git let us track our work on GitHub, where development happens.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 
Minification is the process of minimizing code (removing unnecessary data)  and markup in the web pages and script files.
 It is useful because it reduces load times and bandwidth usage on websites; also improves website speed. 

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?
Bootstrap is a free, open-source front-end development framework for the creation of websites and web apps. Bootstrap is useful for
building web interface layouts because it is a flexible and helpful tool for developers. Bootstrap is also working on every browser, so that's also advantageous to use it. With Bootstrap we can also structure a website in an easy way(which allows you to leverage their grid system) without needing to know about floats or the oddities therein. Bootstrap is based on 12 grid system. 

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?
Nowadays almost every website provides Registration and login functionality. 
With PHP and MySQL it's easier to build a login system and with this solution User Registration and Login is more standardized. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```
In the following method declared question mark(?) means that the value type in question is a nullable type. 
 Nullable types are instances of the System.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection
### Answers:

1. The model-view-controller (MVC) design pattern specifies that an application consist of a data model, presentation information, and control information. The pattern requires that each of these be separated into different objects.
* The model (for example, the data information) contains only the pure application data; it contains no logic describing how to present the data to a user.

* The view (for example, the presentation information) presents the model's data to the user. The view knows how to access the model's data, but it does not know what this data means or what the user can do to manipulate it.

When an @ symbol is followed by a [Razor reserved keyword](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-6.0#razor-reserved-keywords), it transitions into Razor-specific markup. Otherwise, it transitions into plain HTML.
* Finally, the controller (for example, the control information) exists between the view and the model. It listens to events triggered by the view (or another external source) and executes the appropriate reaction to these events. In most cases, the reaction is to call a method on the model. Since the view and the model are connected through a notification mechanism, the result of this action is then automatically reflected in the view.

2. Razor is a markup syntax that let us embed server-based code (Visual Basic and C#) into web pages.Razor supports C# and uses the @ symbol to transition from HTML to C#. Razor evaluates C# expressions and renders them in the HTML output. Razor supports C# and uses the @ symbol to transition from HTML to C#. Razor evaluates C# expressions and renders them in the HTML output.

When an @ symbol is followed by a Razor reserved keyword, it transitions into Razor-specific markup. Otherwise, it transitions into plain HTML.

3. MVVM(Model, View ViewModel) pattern is applied to applications where the presentation and model share the same layer. A main feature of MVVM is that the view is updated automatically to reflect changes to the underlying model.
4.Dependency injection is a definition of providing the objects that an object needs (its dependencies) instead of having it construct them itself. It's a very useful technique for testing, since it allows dependencies to be mocked or stubbed out.
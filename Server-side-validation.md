**\** [Main Page](https://github.com/NinjaVault/NinjaHive/wiki) **\** [Tutorials](https://github.com/NinjaVault/NinjaHive/wiki/Developer-Tutorials) **\** Server side validaiton
#Server side validation
######This tutorial applies to developers
###Introduction
MVC comes with data annotations to perform validation on models. But the validation is mainly client side (*controllers are also part of the client*). Some validation cannot be performed by the client, because you may need access to the database first. So the validation needs to be performed on the server (*business layer*). In this guide we will show you how to perform server side validation on **commands**.

#####Use case scenario
Suppose you have a database entity called `Ninja`. Ninja has a `Name`, but all Ninja's have unique names. The client wants to add a new Ninja and thus performs an `AddNinjaCommand`. The database already has a builtin constraint on uniqueness, but the application doesn't know how to handle this. So you need to write some validation logic, or else the application will just throw an exception and you can never add a new Ninja.

#####How to add validation
First create an implementation of the `IValidator<T>` interface in the **business layer**.
Give the class a *full* and *descriptive* name like this:

    public class NinjasCanOnlyHaveUniqueNames : IValidator<AddNinjaCommand> 
    {
        public IEnumerable<ValidationResult> Validate(AddNinjaCommand instance)
        {
            throw new NotImplementedExcepion();
        }
    }
As for the implementation we need to check if the name already exists in the database. In this example we assume that the Name property exists in the command and that it's a type of `string`.

    public class NinjasCanOnlyHaveUniqueNames : IValidator<AddNinjaCommand> 
    {
        private readonly IRepository<NinjaEntity> ninjaRepository;

        public NinjasCanOnlyHaveUniqueNames(IRepository<NinjaEntity> ninjaRepository)
        {
            this.ninjaRepository = ninjaRepository;
        }

        public IEnumerable<ValidationResult> Validate(AddNinjaCommand instance)
        {
            var ninja = this.ninjaRepository.Entities.SingleOrDefault(n => n.Name == instance.Name);
            if(ninja != null)
            {
                yield return new ValidationResult($"The Ninja with Name '{instance.Name}' already exists");
            }
        }
    }
Now whenever this validation error occurs, the `ValidationCommandHandlerDecorator` will be notified of this and throw a custom `ValidationErrorException` that wraps all the validation results (there could be more validation results of course, since the decorator performs a full validation!).

In our architecture we have created an implementation of the `IValidatableCommandHandler<TCommand>`. In order to catch the validation error, you need to inject one of these babies in your consumer (e.g. controller).
So suppose you have a `NinjaController` with an action called `Create(NinjaModel model)`:

    public class NinjaController : Controller
    {
        private readonly IValidatableCommandHandler<AddNinjaCommand> addNinjaHandler;

        public NinjaController(IValidatableCommandHandler<AddNinjaCommand> addNinjaHandler)
        {
            this.addNinjaHandler = addNinjaHandler;
        }

        //...
        //omit other controller actions for demonstration purposes
        //...

        [HttpPost]
        public ActionResult Create(NinjaModel model)
        {
            var command = new AddNinjaCommand()
            {
                //create command from model
            };

            var result = null;
            this.addNinjaHandler.Handle(command, exception =>
            {
                //add validation results from exception to model 
                result = View(model);
            });

            return result ?? this.RedirectToSuccessPage();
        }
    }
As you can see from the definition of the `IValidatableCommandHandler<TCommand>`, the `Handle` method expects a `validationErrorAction` argument of type `Action<ValidationErrorException>`. The custom exception has a readonly property `ICollection<ValidationResult> ValidationResults` where all the validation results where stored performed by the validation decorator on the server-side.

So we somehow need to prompt the validation results back to the user in our Create view. For this we have the `IValidatable` interface in our **Contract** assembly. If your model implements this interface, then you can consume an extension method in your view that expects this type and will show the validation results back to the user. But first you need to put the validation results in your model. So extending on the previous controller example and also assuming that `NinjaModel` implements `IValidatable`:

    this.addNinjaHandler.Handle(command, exception =>
    {
        model.ValidationResults = exception.ValidationResults;
        result = View(model);
    });
Now in your view just add `@Html.ValidationResultsFor(Model)` inside your **form**, and you are done. This extension method (on the HtmlHelper) does all the magic that you need.

#####Summary
As you can see, no javascript is required to perform server-side validation on our Create POST action.
All you need to do is
-Implement the `IValidator<T>` on the command to perform server side validation for
-Consume the command handler by injecting the `IValidatableCommandHandler<TCommand>`
-Write a validation error action (`Action<ValidationErrorException>`) in your consumer, where you add the validation results in your `IValidatable` model
-Hook up the `@Html.ValidationResultsFor(Model)` extension method in your view's form.
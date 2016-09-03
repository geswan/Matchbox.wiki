#MatchBox A Small IOC  Container#
## Introduction##
MatchBox is a small IOC container. At its heart is a simple Dictionary that has a string and a Delegate as the key/value pair. The key is the Type name and the value is a delegate that encapsulates the getter for the type. It operates by simply looking up the Type name and invoking the delegate that’s associated with it.
## Using the Container##
Registration is the means by which the container is informed of  the identity of an object and the method needed to create it. What makes this container more intuitive than most is that you define the getter method yourself by way of a lambda expression. So to register an instance of IMyClass as MyClass you could write.

     ` Ioc.Register<IMyClass>(()=>new MyClass());  
      //You could also use the object initialiser  
      Ioc.Register<MyViewModel>(()=> new MyViewModel());  
      Ioc.Register<MyView>(()=new MyView{DataContext=ioc.Get<MyViewModel>());`
The compiler converts lambda expressions into delegates of the type `Func<Tin,Treturned>` and it’s this that’s stored in the dictionary.

     `   ///     Registers a Type as a transient
         /// </summary>
         /// <typeparam name="T">The Type</typeparam>
         /// <param name="getter">The delegate used to create the Type</param>
        public void Register<T>(Func<T> getter)
        {
            if (getter == null)
            {
                throw new ArgumentNullException("getter");
            }
            Type type = typeof(T);
            this.Dictionary[type.Name] = getter;
        }
`
To retrieve a Type just call `Ioc.Get<IMyClass>();`

     `  /// <summary>
        ///     Returns an instance of the Type
        /// </summary>
        /// <typeparam name="T">The Type to return</typeparam>
        /// <returns>The Type</returns>
        public T Get<T>()
        {
            Delegate getter;
            if (!this.Dictionary.TryGetValue(typeof(T).Name, out getter))
            {
                throw new InvalidOperationException(UNABLE_TO_FIND + typeof(T).FullName);
            }

            return (T)getter.DynamicInvoke();
        }

`


## Registering a Singleton##
The previous method will  return a new object each time it is called. To register a singleton use something like `RegisterSingleton<IMyClass>(()=>new MyClass());`
This method uses the `Lazy<T>` class. The registered Type’s constructor is only called when the  type is first used. The `Lazy(T)` class is thread safe which is important as singletons are the most likely Types to be running concurrently on different threads.

       `/// <summary>
        ///     Registers a Type as a singleton
        /// </summary>
        /// <typeparam name="T">The Type</typeparam>
        /// <param name="getter">The delegate used to create the Type</param>
        public void RegisterSingleton<T>(Func<T> getter)
        {
            if (getter == null)
            {
                throw new ArgumentNullException("getter");
            }

            var lazy = new Lazy<T>(getter.Invoke);
            Delegate lazyGetter = new Func<T>(() => lazy.Value);
            this.Dictionary[typeof(T).Name] = lazyGetter;
        }
`
## Time Trials##
There is enough functionality in this basic container to be able to test it against one of the big guys, Unity.

     `private static void RunTests()
        {
            var stopwatch = new Stopwatch();
            var unitycontainer = new UnityContainer();
            var matchBox = new MatchBox();
            stopwatch.Start();
            matchBox.Register<ISimpleClass>(()=>new SimpleClass());
            matchBox.RegisterSingleton<IDependency>(()=>new Dependency());
            matchBox.RegisterSingleton<IClassWithDependency>(()=>new    ClassWithDependency(matchBox.Get<IDependency>()));
            matchBox.Get<ISimpleClass>();
            matchBox.Get<IClassWithDependency>();
            stopwatch.Stop();
            long matchBoxTimeLapsed = stopwatch.ElapsedTicks;
            stopwatch.Restart();
            unitycontainer.RegisterType<ISimpleClass, SimpleClass>();
            unitycontainer.RegisterType<IDependency, Dependency>(new ContainerControlledLifetimeManager());
            unitycontainer.RegisterType<IClassWithDependency, ClassWithDependency>(
                new ContainerControlledLifetimeManager());
            unitycontainer.Resolve(typeof(ISimpleClass));
            unitycontainer.Resolve(typeof(IClassWithDependency));
            stopwatch.Stop();
            long unityTimeLapsed = stopwatch.ElapsedTicks;
            Console.WriteLine("MatchBox Time Lapsed {0} ticks", matchBoxTimeLapsed);
            Console.WriteLine("Unity Time Lapsed {0} ticks", unityTimeLapsed);
`
Prints MatchBox 7,081 ticks, Unity 247,285 ticks. 
This result is impressive but Unity supports the Prism framework and the modular design pattern and is much more versatile. So let’s see if the new container can be extended to support these structures.

##Some further Enhancements##
So far we have been supplying the getter explicitly by writing a lambda expression like this.
`Ioc.Register<IMyClass>(()=>new MyClass(ioc.Get<ILogger>));`. But, if we had a factory method that generated the lambda expression using the Class’s ConstructorInfo, we could just write `Ioc.Register<IMyClass,MyClass>()`. The way this is achieved is by using Expressions.
##A brief explanation of Expressions##
Expressions are the means by which the compiler converts Lambda syntax, such as `(n)=>n<20`, into an executable delegate. The Expression class is defined in System.Linq.Expressions. It is, essentially, a data structure. The data is arranged in the form of a tree where each node is itself an expression. This basic arrangement, along with some simple rules for transversing the tree, enables quite complicated expressions to be constructed. Expression is the base class from which other expression classes are derived, their name usually reflects their purpose. So Expression.New represents calling a constructor and Expression.GreaterThan represents a greather than comparison. Expressions are usually built by passing other expressions as parameters to their constructor. There is no need to get involved with the minutia of setting the node values directly.
##Building the Factory Method##
Only Lambda expressions can be compiled, this means that, if there is a type MyType that is dependent upon another Type ILogger, the Lambda expression that needs to be built is 

    `//ioc is the container instance
    ()=>new MyType(ioc.Get<ILogger>);`
###Step 1.###
Get the ConstructorInfo for the required Type.


       `/// <summary>
        /// Gets the ConstructorInfo for the required Type
        /// If there are multiple constructors, return the one with the most
        /// parameters
        /// </summary>
        /// <param name="implementationType">The required Type</param>
        /// <returns>ConstructorInfo</returns>
        private ConstructorInfo GetConstructorInfo(Type implementationType)
        {
            ConstructorInfo[] constructorInfos = implementationType.GetConstructors();
            int infoLength = constructorInfos.Length;
            if (infoLength == 0)
            {
                throw new InvalidOperationException(
                    "The type " + implementationType.FullName + " does not have a public constructor.");
            }
            if (infoLength == 1)
            {
                return constructorInfos[0];
            }
            //if there is more than one constructor
            //use the constructor with the most parameters
            int maxParameters = constructorInfos.Select(c => c.GetParameters().Length).Max();

            return constructorInfos.Single(c => c.GetParameters().Length == maxParameters);
        }`
###Step 2###
From the ConstructorInfo get the ParameterInfo and build an expression for each parameter that represents calling `ioc.Get<Tparam>()`.

       `/// <summary>
        /// Builds an expression that represents ioc.Get_Tparam()
        /// for each parameter in the constructor
        /// </summary>
        /// <param name="parameters">ParameterInfo[]</param>
        /// <returns>Expression[]</returns>
        private Expression[] GetArgumentExpressions(ParameterInfo[] parameters)
        {
            int parameterCount = parameters.Length;
            var argumentExpressions = new Expression[parameterCount];
            ConstantExpression iocContainerExpression = Expression.Constant(this);
          
            MethodInfo get_T_MethodInfo = typeof(MatchBox).GetMethod("Get");

            for (int i = 0; i < parameterCount; i++)
            {
                ParameterInfo parameter = parameters[i];
                // ioc.Get<T>() is a generic method, we need to set T to the parameter Type
                MethodInfo get_MethodInfo = get_T_MethodInfo.MakeGenericMethod(parameter.ParameterType);
                //now build an expression that represents  ioc<T>.Get()
                MethodCallExpression argument = Expression.Call(iocContainerExpression, get_MethodInfo);
               argumentExpressions[i] = argument;
            }
            return argumentExpressions;
        }`
###Step 3###
Finally, use the ConstructorInfo and the parameter expressions to create a New expression, convert it into a Lambda expression and compile it. Here’s the factory method.

       `/// <summary>
        /// Generates a delegate that creates an instance of TPublic
        /// </summary>
        /// <typeparam name="TPublic">The Type to generate</typeparam>
        /// <typeparam name="TImplementation">The particular instance of TPublic to generate</typeparam>
        /// <returns>The getter delegate for TPublic</returns>
        private Func<TPublic> GetFactoryMethod<TPublic, TImplementation>()
        {
            Type implementationType = typeof(TImplementation);
            ConstructorInfo constructorInfo = this.GetConstructorInfo(implementationType);
            ParameterInfo[] parameters = constructorInfo.GetParameters();
            Expression[] argumentExpressions = this.GetArgumentExpressions(parameters);
           //build an expression that represents calling the constructor. The NodeType is 'New'
            NewExpression constructorCallingExpression = Expression.New(constructorInfo, argumentExpressions);
            // Can only compile expression trees that represent  lambda expressions.
            //So need to call  the following
            Expression<Func<TPublic>> lamdaExpression = Expression.Lambda<Func<TPublic>>(constructorCallingExpression);
            //Finally, compile the lambdaExpression into a Delegate and return it
            return lamdaExpression.Compile();
        }`
##Working with the Prism framework.##
The framework is great for producing loosely coupled applications
It interfaces with its ioc container by way of a ServiceLocatorAdapter class of Type IServiceLocatorAdapter and base Class ServiceLocatorImplBase. This class requires that several methods are overridden so that they call the corresponding methods in the container, as illustrated below.

      ` protected override IEnumerable<object> DoGetAllInstances(Type serviceType)
        {
            return this.ioc.DoGetAllInstances(serviceType);
        }

        //Prism usually accesses this method by Type 'serviceType' 
        //with the string parameter 'key' being null
        //But the RequestNavigate method uses the 'key' parameter to access the concrete Type
        protected override object DoGetInstance(Type serviceType, string key)
        {
            if (key != null)
            {
                return this.ioc.GetInstanceFromString(key);
            }

            object obj = this.ioc.DoGetInstance(serviceType);
            if (obj == null)
            {
                return null;
            }
            return obj;
        }
        //Here are the associated methods called by the container
        /// <summary>
        ///     Returns an instance of the Type.
        ///     used by Prism Service Locator
        /// </summary>
        /// <param name="serviceType">The Type to return</param>
        /// <returns>The Type as an object</returns>
        public object DoGetInstance(Type serviceType)
        {
            Delegate getter;
            if (!this.Dictionary.TryGetValue(serviceType.Name, out getter))
            {
                throw new InvalidOperationException(UNABLE_TO_FIND + serviceType.FullName);
            }

            return getter.DynamicInvoke();
        }
        /// <summary>
        ///     Returns a concrete Type
        /// </summary>
        /// <param name="key">the Type name as a string</param>
        /// <returns>The Type as an object</returns>
        public object GetInstanceFromString(string key)
        {
            Delegate getter;
            if (!this.Dictionary.TryGetValue(key, out getter))
            {
                throw new InvalidOperationException(UNABLE_TO_FIND + key);
            }

            return getter.DynamicInvoke();
        }`
##Working with Modules.##
With the modular design pattern, separate concerns within an applications are developed, each within their own project and class library. The responsibility for loading and initialising the modules at run time usually resides with the ioc container. Each module has a class that implements the interface IModule, this interface defines an Initialize method and a property of type IContainer. The container locates the module in the executing assembly, finds the IModule Type, sets the type’s Icontainer property to itself and calls the Initialize method.

       `/// <summary>
        /// Loads & initialises the dlls detailed in the app.config file
        /// </summary>
        public void LoadExternalModules(IConfigurationService configurationService)
        {
            IEnumerable<ModuleDescription> moduleDescriptions =
                this.GetModuleDescriptionsFromConfig(configurationService);

            foreach (ModuleDescription moduleDescription in moduleDescriptions)
            {
                AssemblyName assemblyName = AssemblyName.GetAssemblyName(@".\" + moduleDescription.AssemblyFileName);
                Assembly externalAssembly = Assembly.Load(assemblyName);
                Type[] types = externalAssembly.GetTypes();
                string key = moduleDescription.ModuleTypeName;
                Type type = this.GetModuleType(types, key);
                object obj = Activator.CreateInstance(type);
                var matchBoxModule = obj as MatchBoxModule;
                if (matchBoxModule == null)
                {
                    throw new InvalidOperationException("Unable to create an instance of "+key);
                }
                matchBoxModule.SetContainer(this);
                matchBoxModule.Initialize();
            }
        }`
###Conclusion###
Even though there are many excellent tried and tested ioc containers available, there is a case for constructing  your own both in terms of controlling its footprint size and tailoring the functionality to your requirements. Also, it may turn out to be a good exercise in the use of Generic methods, delegates  and the building of expression trees.
##References##
The idea of calling a delegate from a Dictionary is not new. It has been  used for some time to replace long Switch statements. There’s a reference [here](https://social.msdn.microsoft.com/Forums/en-US/0e4a2fc8-1db3-4093-8b83-83c598044917/syntax-help-calling-a-delegate-from-a-dictionary?forum=csharplanguage) from 2006. 
In 2007 a [blog](https://ayende.com/blog/2886/building-an-ioc-container-in-15-lines-of-code) by Ayende Rahien showed how to build a container in just 15 lines of code using a similar technique. 
In 2013 Rui Jarimba wrote an excellent [article](https://ruijarimba.wordpress.com/2013/10/28/implementing-a-basic-ioc-container-using-csharp/) about implementing  an Ioc container that used `Dictionary<Type,Delegate>`.   
One of the best and most detailed explanations of how to construct a container is the Code Project article [Expandable IoC Container](http://www.codeproject.com/Articles/692888/Expandable-IoC-Container) by Paulo Zemek, posted in 2015. I have adopted and  adapted many of  his ideas, especially the use of expression trees to call multiple constructors. So any credit for originality in that regard should go to Paulo. 













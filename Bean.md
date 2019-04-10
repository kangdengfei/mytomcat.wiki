### Bean管理
根据Spring的功能特征。我们也内置了一个IOC容器来管理我们使用到的对象，对象可以通过注解`@Bean`进行管理，并且可以通过`@Autowired`注解实现对象的自动注入，避免重复创建对象。
##### 定义一个Bean
```
@Bean(name = "userService")//如果不指定name，则使用类名作为bean的名称
public class UserService implements IUserService{
  
}
```
##### 使用Autowired自动注入一个Bean
```
@Bean
@Controller(path = "/student")
public class StudentController {
    @Autowired
    private UserService userService;
}
```
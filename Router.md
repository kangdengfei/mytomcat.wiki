#### 自定义路由
跟Spring一样，我们可以通过`@Controller`注解来自定义一个Controller.`@RequestMapping`注解用在方法上。通过
`@Controller`+`@RequestMapping`可以唯一定义一个http请求。`@Param` 注解用在方法参数上，通过使用该注解可以自动将基本类型转换成POJO对象。基础类型的参数必须使用`@Param`注解进行标识，POJO对象可以不使用`@Param`标识。

##### 使用示例
```
@Bean // 如果需要使用Autowired注解，则该类自身需要使用Bean注解标注
@Controller(path = "/student")
public class StudentController {
    @Autowired
    private UserService userService;
    @RequestMapping(path = "/getStudent")
    public Student getStudent(@Param(key="id", notNull=true) Integer id){
        return userService.getStudent(id);
    }

    @RequestMapping(path = "/addStudent",requestMethod = RequestMethod.PSOT,responseType = ResponseType.JSON)
    public Student queryStudent(MyRquest myRequest){
        return new Student(myRequest.getAge(),myRequest.getName());
    }
}
```
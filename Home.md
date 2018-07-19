1. [配置](https://github.com/lengluo/VCSoftware/wiki/配置)
2. [日志](https://github.com/lengluo/VCSoftware/wiki/日志模块)
3. [数据访问](https://github.com/lengluo/VCSoftware/wiki/数据访问)
4. [缓存](https://github.com/lengluo/VCSoftware/wiki/缓存)

## **一、开始使用**

 ##1、 新建.net core 2.0站点，Startup继承VCStartup，重载ConfigureServices和Configure方法
```
public class Startup : VCStartup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public override void ConfigureServices(IServiceCollection services)
        {
            base.ConfigureServices(services);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public override void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            base.Configure(app, env);
        }
    }
```
 ##2、配置log4net

配置文件（默认appsettings.json)中log节点

`"log4net": "log4net.config"`

添加log4net.config文件

错误提示：

com.ecwid.consul.v1.OperationException: OperationException(statusCode=403, statusMessage='Forbidden', statusContent='Permission denied')

1、添加依赖

        <dependency>
            <groupId>com.yj.support</groupId>
            <artifactId>spring-consul-token-support</artifactId>
            <version>1.0.0-SNAPSHOT</version>
        </dependency>
2、导入示例

@SpringBootApplication
@Import(YjConsulHeartbeatAutoConfiguration.class)
public class SampleBootstrap {
    public static void main(String[] args) {
        SpringApplication.run(SampleBootstrap.class);
    }
}




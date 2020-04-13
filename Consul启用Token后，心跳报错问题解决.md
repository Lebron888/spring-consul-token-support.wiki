1、添加依赖

        <dependency>
            <groupId>com.yj.support</groupId>
            <artifactId>spring-consul-token-support</artifactId>
            <version>1.0.0-SNAPSHOT</version>
        </dependency>
2、import

@SpringBootApplication
@Import(YjConsulHeartbeatAutoConfiguration.class)
public class SampleBootstrap {
    public static void main(String[] args) {
        SpringApplication.run(SampleBootstrap.class);
    }
}


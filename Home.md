

@Repository
public interface Hdao extends JpaRepository<JpaTest,Integer> {
}

集成JapRepository时需要开启@EnableJpaRepositories才能获取到实例化的对象
@EnableJpaRepositories
@SpringBootApplication
public class MainApplication {
    public static void main(String[] args) {
        SpringApplication.run(MainApplication.class,args);
    }
}

## Welcome to the spring-boot-webservice-demo wiki!
### The repo has the Spring boot project to implement simple REST web services and the following is the quick overview of the project for quick reference.
The following are the steps that need to be followed to create web services using spring boot.
1. Head to [Spring Initializr](https://start.spring.io) and enter your desired values for group id and artifact id. For Dependencies section, add the dependencies that you need. For this project, I have selected Web, JPA, H2, Devtools as the dependencies. Click on generate Project and then unzip the file that is downloaded on to your machine.
2. Import the project into eclipse and wait for the build to complete(the maven dependencies will be downloaded and the project will be built)
3. Now for the coding part, the following are the steps
* Create the beans in their respective package
* Using the annotations, `@Entity`,`@id`,`@GeneratedValue`,`@ManyToOne`,`@OneToMany` etc., do the ORM mapping(Map the beans to the DB Entities). Don't forget to add `@JsonIgnore` annotation to the entities belonging to other tables (it prevents the infinate recurcive JSON generation.
* In this project, we are using the in memory database H2 and the embedded tomcat for ease of demo.
* Create the sample data using insert queries and save it to the resources folder with the file name as data.sql
* In eclipse, run the SocialNetworkApplication.java as Java Application and wait for the application to start.
* Once the application is started, visit the [h2 DB Console](http://localhost:8080/h2-console/login.do) to see if the sample data is populated or not.
` jdbc:h2:mem:testdb` 
![config](https://s31.postimg.cc/q75vzdw2j/Untitled.png)
* Create a repository like the one below that will talk to the database and will provide the methods to interact with the database.
`@Repository
public interface PostRepository extends JpaRepository<Post, Long>{
}`
* Create resource classes for the beans that you want to expose in the webservice and configure the paths for the operations on the resources
4. For documentation part, add the following swagger and swagger-ui dependencies to the `pom.xml`
`		<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger2</artifactId>
			<version>2.6.1</version>
		</dependency>
		<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger-ui</artifactId>
			<version>2.0.2</version>
		</dependency>
`
5. Create a Swagger Config class to provide configure the Swagger api documentation
`
@Configuration
@EnableSwagger2
public class SwaggerConfig {
	public static final Contact DEFAULT_CONTACT = new Contact(
			"Sai Gollanapalli", "http://gsai.me", "sai.g@asu.edu");

	public static final ApiInfo DEFAULT_API_INFO = new ApiInfo(
			"Awesome API Title", "Awesome API Description", "1.0",
			"urn:tos", DEFAULT_CONTACT, 
			"Apache 2.0", "http://www.apache.org/licenses/LICENSE-2.0");
	private static final Set<String> DEFAULT_PRODUCES_AND_CONSUMES = 
			new HashSet<String>(Arrays.asList("application/json",
					"application/xml"));

	@Bean
	public Docket api() {
		return new Docket(DocumentationType.SWAGGER_2)
				.apiInfo(DEFAULT_API_INFO)
				.produces(DEFAULT_PRODUCES_AND_CONSUMES)
				.consumes(DEFAULT_PRODUCES_AND_CONSUMES);
	}
}
`

6. Now head to the [Swagger UI](http://localhost:8080/swagger-ui.html) to see the documentation.

The project is implemented by following the [Udemy Lecture](https://walmart.udemy.com/spring-web-services-tutorial/learn/v4/) of [in28minutes](http://www.in28minutes.com/)

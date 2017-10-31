# 修改pom.xml,原本为pom1，修改成为pom2
  <pre style='color:#000000;background:#ffffff;'>&lt;build>
    &lt;plugins>
      &lt;plugin>
        &lt;groupId>org.springframework.boot&lt;/groupId>
        &lt;artifactId>spring-boot-maven-plugin&lt;/artifactId>
        &lt;executions>
          &lt;execution>
            &lt;goals>
              &lt;goal>build-info&lt;/goal>
            &lt;/goals>
            &lt;configuration>
              &lt;additionalProperties>
                &lt;encoding.source>$<span style='color:#800080; '>{</span>project<span style='color:#808030; '>.</span>build<span style='color:#808030; '>.</span>sourceEncoding<span style='color:#800080; '>}</span>&lt;/encoding.source>
                &lt;encoding.reporting>$<span style='color:#800080; '>{</span>project<span style='color:#808030; '>.</span>reporting<span style='color:#808030; '>.</span>outputEncoding<span style='color:#800080; '>}</span>&lt;/encoding.reporting>
                &lt;java.source>$<span style='color:#800080; '>{</span>maven<span style='color:#808030; '>.</span>compiler<span style='color:#808030; '>.</span>source<span style='color:#800080; '>}</span>&lt;/java.source>
                &lt;java.target>$<span style='color:#800080; '>{</span>maven<span style='color:#808030; '>.</span>compiler<span style='color:#808030; '>.</span>target<span style='color:#800080; '>}</span>&lt;/java.target>
              &lt;/additionalProperties>
            &lt;/configuration>
          &lt;/execution>
        &lt;/executions>
      &lt;/plugin>
  &lt;!--    &lt;plugin>
        &lt;groupId>org.mybatis.generator&lt;/groupId>
        &lt;artifactId>mybatis-generator-maven-plugin&lt;/artifactId>
        &lt;version>1.3.2&lt;/version>
        &lt;configuration>
          &lt;configurationFile>src/main/resources/mybatis-generator/generatorConfig.xml&lt;/configurationFile>
          &lt;verbose>true&lt;/verbose>
          &lt;overwrite>true&lt;/overwrite>
        &lt;/configuration>
        &lt;executions>
          &lt;execution>
            &lt;id>Generate MyBatis Artifacts&lt;/id>
            &lt;goals>
              &lt;goal>generate&lt;/goal>
            &lt;/goals>
          &lt;/execution>
        &lt;/executions>
        &lt;dependencies>
          &lt;dependency>
            &lt;groupId>org.mybatis.generator&lt;/groupId>
            &lt;artifactId>mybatis-generator-core&lt;/artifactId>
            &lt;version>1.3.2&lt;/version>
          &lt;/dependency>
        &lt;/dependencies>
      &lt;/plugin> -->
    &lt;/plugins>
  &lt;/build>
</pre>
  
    其中<configurationFile>src/main/resources/mybatis-generator/generatorConfig.xml</configurationFile>，  <build>内层添加
    <pluginManagement>

  <pre style='color:#000000;background:#ffffff;'>&lt;build>
  &lt;pluginManagement>
    &lt;plugins>
      &lt;plugin>
        &lt;groupId>org.springframework.boot&lt;/groupId>
        &lt;artifactId>spring-boot-maven-plugin&lt;/artifactId>
        &lt;executions>
          &lt;execution>
            &lt;goals>
              &lt;goal>build-info&lt;/goal>
            &lt;/goals>
            &lt;configuration>
              &lt;additionalProperties>
                &lt;encoding.source>$<span style='color:#800080; '>{</span>project<span style='color:#808030; '>.</span>build<span style='color:#808030; '>.</span>sourceEncoding<span style='color:#800080; '>}</span>&lt;/encoding.source>
                &lt;encoding.reporting>$<span style='color:#800080; '>{</span>project<span style='color:#808030; '>.</span>reporting<span style='color:#808030; '>.</span>outputEncoding<span style='color:#800080; '>}</span>&lt;/encoding.reporting>
                &lt;java.source>$<span style='color:#800080; '>{</span>maven<span style='color:#808030; '>.</span>compiler<span style='color:#808030; '>.</span>source<span style='color:#800080; '>}</span>&lt;/java.source>
                &lt;java.target>$<span style='color:#800080; '>{</span>maven<span style='color:#808030; '>.</span>compiler<span style='color:#808030; '>.</span>target<span style='color:#800080; '>}</span>&lt;/java.target>
              &lt;/additionalProperties>
            &lt;/configuration>
          &lt;/execution>
        &lt;/executions>
      &lt;/plugin>
     &lt;plugin>
        &lt;groupId>org.mybatis.generator&lt;/groupId>
        &lt;artifactId>mybatis-generator-maven-plugin&lt;/artifactId>
        &lt;version>1.3.2&lt;/version>
        &lt;configuration>
          &lt;configurationFile>src/main/resources/mybatis-generator/generatorConfig.xml&lt;/configurationFile>
          &lt;verbose>true&lt;/verbose>
          &lt;overwrite>true&lt;/overwrite>
        &lt;/configuration>
        &lt;executions>
          &lt;execution>
            &lt;id>Generate MyBatis Artifacts&lt;/id>
            &lt;goals>
              &lt;goal>generate&lt;/goal>
            &lt;/goals>
          &lt;/execution>
        &lt;/executions>
        &lt;dependencies>
          &lt;dependency>
            &lt;groupId>org.mybatis.generator&lt;/groupId>
            &lt;artifactId>mybatis-generator-core&lt;/artifactId>
            &lt;version>1.3.2&lt;/version>
          &lt;/dependency>
        &lt;/dependencies>
      &lt;/plugin>
    &lt;/plugins>
    &lt;/pluginManagement>
  &lt;/build>
</pre>
# generatorConfig.xml.apk文件修改为generatorConfig.xml（该文件可修改控制生成）
    其中：
<pre style='color:#000000;background:#ffffff;'><span style='color:#a65700; '>&lt;</span><span style='color:#5f5035; '>classPathEntry</span>
      <span style='color:#274796; '>location</span><span style='color:#808030; '>=</span><span style='color:#800000; '>"</span><span style='color:#0000e6; '>C:/Users/Administrator/.m2/repository/org/postgresql/postgresql/9.4.1212/postgresql-9.4.1212.jar</span><span style='color:#800000; '>"</span><span style='color:#a65700; '>/></span>
    <span style='color:#a65700; '>&lt;</span><span style='color:#5f5035; '>context</span> <span style='color:#274796; '>id</span><span style='color:#808030; '>=</span><span style='color:#800000; '>"</span><span style='color:#0000e6; '>my</span><span style='color:#800000; '>"</span> <span style='color:#274796; '>targetRuntime</span><span style='color:#808030; '>=</span><span style='color:#800000; '>"</span><span style='color:#0000e6; '>MyBatis3</span><span style='color:#800000; '>"</span><span style='color:#a65700; '>></span>

        <span style='color:#a65700; '>&lt;</span><span style='color:#5f5035; '>jdbcConnection</span> <span style='color:#274796; '>driverClass</span><span style='color:#808030; '>=</span><span style='color:#800000; '>"</span><span style='color:#0000e6; '>org.postgresql.Driver</span><span style='color:#800000; '>"</span>
                        <span style='color:#274796; '>connectionURL</span><span style='color:#808030; '>=</span><span style='color:#800000; '>"</span><span style='color:#0000e6; '>jdbc:postgresql://127.0.0.1:5432/mydb?user=postgres</span><span style='color:#074726; '>&amp;</span><span style='color:#074726; '>amp</span><span style='color:#074726; '>;</span><span style='color:#0000e6; '>password=lilu</span><span style='color:#800000; '>"</span> <span style='color:#a65700; '>/></span>
</pre>
# 执行方法一、控制台跳转到自己的工程目录下，使用命令：mvn mybatis-generator:generate
# 执行方法二、在eclipse 中，选择pom.xml文件，击右键先择Run AS——>Maven Build… ——>在Goals框中输入：mybatis-generator:generate
    详细可以参考：http://blog.csdn.net/PL_12345_/article/details/70260069
# 调整文件位置，entity类里面添加  implements Serializable  及ID<br>

              <!-- 生成的entity，将自带implements Serializable -->
		<plugin type="org.mybatis.generator.plugins.SerializablePlugin"></plugin>
		<commentGenerator>
			<!-- 是否去除自动生成的注释 true：是 ： false:否 -->
			<property name="suppressAllComments" value="true" />
		</commentGenerator>
## mybatis-generator 自增长ID 的获取
### 第一种方式，配置generator:
generatorconfig.xml文件的末尾添加：<br>
` <table tableName="u_checkobj" schema="">`<br>
 `<property value="true" name="useActualColumnNames"/>`<br>
 `<generatedKey identity="true" sqlStatement=" SELECT currval('u_checkobj_oid_seq') AS oid " column="oid"/>`
 `</table>`
然后正常执行即可。
### 第二种方式，直接修改XXmapper.xml
在Mapper文件中添加属性“useGeneratedKeys”和“keyProperty” 如:<br>
 `<insert id="insertSelective" parameterType="EnterpriseCase" useGeneratedKeys="true" keyProperty="oid">  `<br>
	    `insert into xxx    `<br>
 `</insert>`

   wiki格式转换参考：https://social.technet.microsoft.com/wiki/zh-cn/contents/articles/9758.wiki.aspx
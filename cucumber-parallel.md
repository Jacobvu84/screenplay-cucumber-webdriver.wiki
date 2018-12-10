```
        <profile>
            <id>cucumber-parallel</id>
            <build>
                <plugins>
                    <plugin>
                        <artifactId>maven-failsafe-plugin</artifactId>
                        <version>2.18.1</version>
                        <configuration>
                            <includes>
                                <include>**/*IT.java</include>
                            </includes>
                            <parallel>classes</parallel>
                            <threadCount>3</threadCount>
                        </configuration>
                        <executions>
                            <execution>
                                <goals>
                                    <goal>integration-test</goal>
                                    <goal>verify</goal>
                                </goals>
                            </execution>
                        </executions>
                    </plugin>
                    <plugin>
                        <groupId>com.github.temyers</groupId>
                        <artifactId>cucumber-jvm-parallel-plugin</artifactId>
                        <version>4.0.0</version>
                        <executions>
                            <execution>
                                <id>generateRunners</id>
                                <phase>generate-test-sources</phase>
                                <goals>
                                    <goal>generateRunners</goal>
                                </goals>
                                <configuration>
                                    <glue>
                                        <package>com.asksqa.blogspot.</package>
                                    </glue>
                                    <featuresDirectory>src/test/resources/features/</featuresDirectory>
                                    <cucumberOutputDir>target/cucumber-parallel</cucumberOutputDir>
                                    <!--<tags>-->
                                        <!--<tag>${tags}</tag>-->
                                    <!--</tags>-->

                                    <strict>true</strict>
                                    <!-- Generate TestNG runners instead of JUnit ones. -->
                                    <useTestNG>false</useTestNG>
                                    <!-- The naming scheme to use for the generated test classes. One
                                      of 'simple' or 'feature-title' -->
                                    <namingScheme>pattern</namingScheme>
                                    <!-- The class naming pattern to use. Only required/used if naming
                                      scheme is 'pattern'. -->
                                    <namingPattern>Parallel{c}IT</namingPattern>
                                    <!-- One of [SCENARIO, FEATURE]. SCENARIO generates one runner per
                                      scenario. FEATURE generates a runner per feature. -->
                                    <parallelScheme>FEATURE</parallelScheme>
                                    <!-- Specify a custom template for the generated sources 
                                                       (this is a path relative to the project base directory) -->
                                    <customVmTemplate>src/test/resources/cucumber-symch-junit-runner.vm</customVmTemplate>
                                    <packageName>com.asksqa.blogspot</packageName>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
```
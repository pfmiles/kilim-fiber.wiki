# 使用说明

首先在项目中加入最新kilim-fiber的项目依赖: https://github.com/pfmiles/kilim-fiber/releases  

然后就可以使用fiber来写程序，如：  

```
package test;

import kilim.Pausable;
import kilim.Task;

public class App extends Task {

    public static void main(String... args) throws Exception {
        App a = new App();
        System.out.println("first run:");
        a.run();
        System.out.println("second run:");
        a.run();
    }

    public void execute() throws Pausable, Exception {
        Sam s = new Sam();
        System.out.println("Hello");
        s.test();
        System.out.println("World");
    }

}
```
```
package test;

import kilim.Pausable;
import kilim.Task;

/**
 * @author <a href="mailto:miles.wy.1@gmail.com">pf_miles</a>
 * 
 */
public class Sam {
    public void test() throws Pausable {
        System.out.println("before yield");
        Task.yield();
        System.out.println("after yield");
    }
}
```

上面的程序直接运行会报这样的错误：
```
############################################################
Task class xxx has either not been woven or the classpath is incorrect
############################################################
```
这是因为kilim-fiber是通过字节码增强来实现fiber的，因此还需在pom.xml里配置字节码增强插件，使其在mvn编译过程中做字节码增强：  
```
<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>exec-maven-plugin</artifactId>
				<executions>
					<execution>
						<phase>process-classes</phase>
						<goals>
							<goal>exec</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
                <classpathScope>compile</classpathScope>
					<executable>java</executable>
					<arguments>
						<argument>-classpath</argument>
						<classpath />
						<argument>kilim.tools.Weaver</argument>
						<argument>-d</argument>
						<argument>${project.build.outputDirectory}</argument>
						<argument>${project.build.outputDirectory}</argument>
					</arguments>
				</configuration>
			</plugin>
```
上面这个exe插件在maven执行的`process-classes`阶段执行了一个叫`kilim.tools.Weaver`main函数程序， 对`${project.build.outputDirectory}`这个位置(即编译的输出目录，存放编译结果.class文件的地方)的所有.class文件做字节码增强；  
这里指定了2个`${project.build.outputDirectory}`目录，其中第一个，也就是紧跟`-d`参数的那个目录，是字节码增强后的.class文件存放位置；  
而第二个`${project.build.outputDirectory}`参数则是想要做字节码增强的.class文件的原始存放位置，这两个位置被设置成了同一个，其意义也就是in-place地做字节码增强了;  

也就是说，上面这段app程序，写好后直接在IDE里面运行不会成功，写好后需要先执行一次`mvn install`, 才能在IDE中运行  

上面这种weaving方式，是在mvn编译过程中，直接对.class文件做的weaving， 这种方式对一般的单jar包、单war包工程好用；  
但试想一下： 假如你要发布的是一个类库类工程，也就是说，这个jar包是需要被放在公共repository中供他人引用的，那么直接放进去一个被weaving过的jar包，是必会影响其中的api、方法签名；这可能不是一个好做法， 那么能否做到放入公共repository的是未经weaving的jar包，而当该jar包被引用下来、打包的最终的产品包中使用时再对其进行weaving呢？  

这样的办法当然是有的：  
那就是直接对jar/war包进行weaving的插件配置了：  
```
<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>exec-maven-plugin</artifactId>
				<executions>
					<execution>
						<phase>package</phase>
						<goals>
							<goal>exec</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
				    <classpathScope>compile</classpathScope>
					<executable>java</executable>
					<arguments>
						<argument>-classpath</argument>
						<classpath />
						<argument>kilim.tools.Weaver</argument>
						<argument>-d</argument>
						<argument>${project.build.directory}/${project.artifactId}-${project.version}.war</argument>
						<argument>-i</argument>
						<argument>^com\.test\.(hello|world|cloud)\..*$</argument>
						<argument>${project.build.directory}/${project.artifactId}-${project.version}.war</argument>
					</arguments>
				</configuration>
			</plugin>
```
这份weaving配置的源头和目的地都是war包，也就是直接对打包好的成品war包做字节码增强，这种方式较为推荐，基于前面描述过的原因;  

上面的weaving配置还多出了一个`-i`配置，后面跟着一个正则表达式(java中的正则语法), 这个是`include`的意思，即扫描过程中，只会考虑weaving能被匹配上的class，这能加快weaving效率、同时避免由于classpath引用的不完整性带来的一些无关紧要的错误  

(注：如class A引用了class B,但class B并不在运行期classpath中，且在程序实际执行过程中永远也不会走到需要加载class B的逻辑上，这时其实class B的不存在是无关紧要的, 但若不限定kilim-fiber的weaving范围的话，很可能就会顺藤摸瓜分析到class B头上，然后抛出ClassNotFound错误, 这其实是没有必要的)  

上述对war包进行weaving的插件配置，对jar包也同样适用

经过正确配置和编译之后，上述app程序的输出结果应为：
```
first run:
Hello
before yield
second run:
after yield
World
```
即：`before yield`和`after yield`之间，经历了一次fiber yield

# 相对于老kilim库的改进 & bugfixes
在issues列表中，记录了所有的，kilim-fiber相对于原生的kilim库的改进和bugfix，其中主要的改进点如下：  

1. 直接包含了asm5库到kilim-fiber中，修改了包名前缀，使其不会和用户应用中的asm版本冲突；若不这么做，这种冲突会很常见，因为asm库很常见  
1. 由于目前kilim的最新代码针对jdk8，因此在字节码分析过程中,会把只有一个方法的interface判断为SAM(single abstract method), 并会为其写入SAM对应的字节码，但这种字节码只能被jdk8识别，这样会导致jdk1.6/1.7无法使用；kilim-fiber已修复该问题，使其可以在jdk1.6/1.7使用
1. 原本的kilim没有war包/jar包weaving功能，只有针对文件或文件夹的weaving功能，kilim-fiber开发了war/jar weaving功能  
1. 原本的kilim没有考虑到实际应用中，方法调用链层次可能存在额外的、被cglib等工具生成的额外stack frame的情况，这种情况会导致在应用抛错时，kilim对调用栈祯的校准逻辑出错，甚至栈深度计算错误，引发较严重的问题，kilim-fiber修复了此问题
1. 在对interface的方法做weaving时，原本的kilim会去掉method的abstract修饰符，而不带abstract的interface方法只有jdk1.8才允许，这会导致低版本jdk无法接受该字节码，kilim-fiber已修复

# 常见问题FAQ

* 抛错：
```
############################################################
Task class xxx has either not been woven or the classpath is incorrect
############################################################
```
这种错误是由于代码未经kilim-fiber做字节码增强导致；  
只需按照上述使用步骤正确配置weaving插件即可;

* 抛错：
```
Caused by: java.lang.ClassFormatError: Method xxx in class com/test/XxxInvoker has illegal modifiers: 0x1
```
这种错误目前只可能出现在这种情况：  
使用jdk1.8编译、然后使用小于1.8版本的jvm运行程序时抛出  
因为1.8的jvm允许interface中的方法不带abstract关键字，但1.8以前的jvm不允许  
要避免此问题，最好做到“不要使用1.8版jdk编译、再用较低版本jvm运行”
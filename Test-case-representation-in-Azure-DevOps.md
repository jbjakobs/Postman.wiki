
## How does test cases based on MSTest fit into ADO?
MSTest is a Microsoft based unit test type framework, and is equivalent to many other unit test framework, like nunit, junit, Google test, etc.
The source code for a test class typically looks like

[TestClass]
public class MyTestSuite 
{
  [TestMethod]
  public void MyTestCase1()
  {
     //Test code
  }

  [TestMethod]
  public void MyTestCase2()
  {
     //Test code
  }
}

When compiling a MSTest project in Visual Studio (VS), you can execute test cases in the Test Explorer  window. If you run use these automated test cases in a Test Plan, you would need to do the following:

1. Manually create a workitem of type Test Case in ADO.
2. From Test Explorer in VS, map the coded test case to the work item Test Case in ADO. Doing this will fill out the "Associated Automation" tab in the work item Test Case you mapped to, enabling ADO to know where to find that automated case, when you want to run it.

## How does test cases based on Postman fit into ADO?
First of all, it is relevant to understand how Postman test cases are structured, and how you save Postman test cases into ADO. In Postman, a collection has a layout like:

MyCollection1
  MyFolder1
    Request1
    Request2
  MyFolder2
    Request3
    Request4
MyCollection2
  MyFolder1
    Request1
    Request2
    Request3

So, a collection can contain folders, which in turn can contain requests. This is very similar to the layout of MSTest described above. Since this implementation use MSTest as a wrapper to execute Postman tests, the following, natural mapping has been made:

MSTest TestClass = Postman Collection
MSTest TestMethod = Postman Folder

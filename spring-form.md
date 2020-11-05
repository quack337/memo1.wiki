```jsp
<%@ taglib uri="http://www.springframework.org/tags/form" prefix="form" %>

<form:form method="post" modelAttribute="student">  

  <form:input path="studentNumber" />
  <form:select path="departmentId" itemValue="id" itemLabel="departmentName" items="${ departments }" />

</form:form>
```

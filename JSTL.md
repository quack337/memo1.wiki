# core
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<c:forEach var="student" items="${ students }">
</c:forEach>

<c:if test="${ student.id > 0 }">
</c:if>

<c:url var="R" value="/" />
<link rel="stylesheet" type="text/css" href="${R}common.css">
<script src="${R}common.js"></script>
```

# fmt
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt" %>

<fmt:formatDate pattern="yyyy-MM-dd a hh:mm:ss" value="${ now }" />
</fmt:formatDate>
```
	<%@ taglib uri="http://www.springframework.org/tags/form" prefix="form"%>
스프링 폼 태그는 webmvc.jar 파일안에 있는 spring-form.tld를 필요로 합니다.<br>
jsp파일 상단에 다음과 같이 선언합니다.<br>

 	<form:form class="mainform" method="get"
		action="${pageContext.request.contextPath}/doCreatePreferSubject"
		modelAttribute="preferSubject">
		<h3>선호 과목 사전 수강신청</h3>
 		<table>
 			<tr>
 				<td>과목코드</td>
				<td><form:input class="et_text" type="text" path="subjectcode" /></td>
			<tr>
			
 선호 교과목 사전 수강 신청을 할 수 있는 createPreferSubject.jsp 의 일부입니다.<br>
 입력form에 입력 후, request를 요청하면 DB에 새로운 선호 교과목이 수강 신청이 되며 DB에 추가됩니다.<br>
 입력form에 입력란에는, modelAttibute 객체의 매칭된 변수값이 그대로 입력 됩니다.<br>
 매칭은 path 를 통해 이루어집니다. path에는 각 객체의 변수명을 명시해 줍니다.<br>

	@RequestMapping(value = "/doCreatePreferSubject")
	public String addPreferSubejct(Model model, @Valid PreferSubject preferSubject, BindingResult result) {
		if (result.hasErrors()) {
			return "createPreferSubject";
		}
		preferSubjectService.insert(preferSubject);
		return "createdPreferSubject";
	}


수강 신청이 요청 된다면 각 값은 매칭되어 객체로써 메소드 인자로 전달 됩니다.<br>
이때 hibernate-validator를 이용하여 입력된 값의 유효성 검사를 합니다.<br>
@Valid annotation을 통하여, 유효성 검사를 명시하여 줍니다.<br>


	public class PreferSubject {
		@NotEmpty(message = "put data!")
		@Pattern(regexp = "^[a-zA-z]{3}[0-9]{4}$", message = "Invalid data pattern, Fit pattern 'AAA0000'")
		private String subjectcode;
	
		@NotEmpty(message = "put data!")
		private String subjectname;
	
		@NotEmpty(message = "put data!")
		@Size(min = 2, max = 2, message = "incorrect data size, Fit size 2!")
		private String division;
	
		
		@NotNull(message = "put data!")
		@Min(value=0, message="more than 0")
		@Max(value=3, message="less than 4")
		private Integer credit;


객체인 PreferSubject 에는 변수에 annotation이 달려 있으며, 유효성을 확인 합니다.<br>
예를 들어 비워있지는 않는지, 사이즈는 몇인지, 정해진 형식이 맞는지를 확인합니다.<br>

	@RequestMapping(value = "/doCreatePreferSubject")
	public String addPreferSubejct(Model model, @Valid PreferSubject preferSubject, BindingResult result) {
		if (result.hasErrors()) {
			return "createPreferSubject";
		}
		preferSubjectService.insert(preferSubject);
		return "createdPreferSubject";
	}

유효성 검사가 완료된다면, BindingResult 객체로 결과가 전달됩니다.<br>
만약 Error가 발생 하였다면, 에러를 명시하여주고 같은 페이지를 다시 보여줄 것입니다.<br>
이 때 model 에는 자동으로 preferSubject가 추가됩니다.<br>
앞서 말했듯이, spring form을 이용하여, preferSubject의 변수들이 각 입력 form에 매칭되어,<br>
입력란에 입력되며, 이로 인하여 내용을 잃지 않고 유지 할 수 있습니다.<br>
그렇지 않다면 성공적으로 요청이 완료되었음을 보여 줄 것입니다.<br>


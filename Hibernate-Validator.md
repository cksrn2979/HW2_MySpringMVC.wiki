Hibernate Validator를 이용한 스프링 유효성 검사

	@RequestMapping(value = "/doCreatePreferSubject")
	public String addPreferSubejct(Model model, @Valid PreferSubject preferSubject, BindingResult result) {
		if (result.hasErrors()) {
			return "createPreferSubject";
		}

		preferSubjectService.insert(preferSubject);

		return "createdPreferSubject";
	}
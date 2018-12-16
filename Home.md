Welcome to the hellpSpringMVC wiki!



<학기별 이수 학점 조회>
OfferController
refer에서 가져온 값을 찾으려는 년도,학기를 넘겨줘 해당 값을 DB에서 찾는다.
OfferService
해당되는 년도와 학기를 통해 수강했던 과목들을 가져온다.
OfferDAO
년도와 학기에 해당하는 학점을 더해서 찾아온다.
링크버튼을 누르면 년도와 학기를 기준으로 그때 수강했던 과목들의 상세정보 보기가 가능하다.

<수강 신청하기>
OfferController
수강신청시 잘못된 값을 입력하면 검증을한다.
OfferService
DB 레코드 추가로 수강하고자하는 과목을 추가할 수 있다.
OfferDAO
year, term, subject, code, division, grade로 입력받은 값을 DB에 저장한다.

<수강 신청 조회>
OfferController
@RequestMapping("/next")
	public String NextOffer(Model model) {

		List<Offer> offer = offerService.getNext();
		model.addAttribute("offer", offer);

		return "next";
	}
OfferService
다음 년도, 다음 학기 수강신청 정보 내역을 가져온다.
OfferDAO
2019년도 1학기 내역만 가져오게 한다.
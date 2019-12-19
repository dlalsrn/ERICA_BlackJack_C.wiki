# ㅁㄴㄹㅇ

void Add_Node(node* head, Deck card) // 카드를 하나씩 이어주는 함수
{
	if (head->card.shape == 0) // 아무 카드도 안받은 상태일 때
	{
		head->card = card;
		head->next = NULL;
	}
	else // 두 번째 카드 부터
	{
		if (head->next != NULL)
			Add_Node(head->next, card);
		else
		{
			node* temp = (node*)malloc(sizeof(node)); // node만큼 크기를 할당받은 후 카드와 주소값 이어주기
			temp->card = card;
			temp->next = NULL;
			head->next = temp;
		}
	}
}
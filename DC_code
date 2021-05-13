int main(int argc, char* argv[])
{

	int plaintext, plaintext_, ciphertext, ciphertext_, i, key, keycount[16], tmp;
	int inputdiff, diff = 0xc; //순서대로 입력차분, 키 추측시 필요한 차분, #키 추측시 필요한 차분이 모두 0xC로 동일
	memset(keycount, 0, 16 * sizeof(int));


	/**********************************************#path2*************************************************/
	// #path2, 1번째 블록에 입력 차분
	inputdiff = 0x9000;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++) // 16^4 평문 쌍 생성
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_); // 암호문 쌍 차분 임시 저장
		if ((((tmp >> 12) & 0xf) != 0) && (((tmp >> 8) & 0xf) == 0) && (((tmp >> 4) & 0xf) == 0) && ((tmp & 0xf) == 0)) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext>>12)&0xf) ^ key] ^ InverseSbox[((ciphertext_>>12)&0xf) ^ key]) == diff ) keycount[key]++;  
				//블록(4-bit) 추측이므로 차분이 4-bit 자리를 넘어선 곳에 존재한다면 해당 비트를 제일 마지막으로 끌고와서 연산한다
			}
		} 
	}
	printf("1번째 블록 4-bit 라운드 키\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n",i, keycount[i]);
	}
	printf("\n");
	/**********************************************#path2*************************************************/

	
	memset(keycount, 0, 16 * sizeof(int));


	/**********************************************#path5*************************************************/
	// #path5, 4번째 블록에 입력 차분
	inputdiff = 0x0009;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++)
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_);
		if ((((tmp >> 8) & 0xf) != 0) && (((tmp >> 12) & 0xf) == 0) && ((tmp&0xf) == 0) && (((tmp>>4)&0xf)==0) ) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext >> 8)&0xf) ^ key] ^ InverseSbox[((ciphertext_ >> 8)&0xf) ^ key]) == diff ) keycount[key]++;
			}
		}
	}
	printf("2번째 블록 4-bit 라운드 키\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");
	/**********************************************#path5*************************************************/

	
	memset(keycount, 0, 16 * sizeof(int));


	/**********************************************#path3*************************************************/
	// #path3, 2번째 블록에 입력 차분,
	inputdiff = 0x0900;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++)
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_);
		if ((((tmp >> 4) & 0xf) != 0) && ((tmp & 0xf) == 0) && (((tmp >> 8) & 0xf) == 0) && (((tmp>>12)&0xf)==0) ) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext >> 4)&0xf) ^ key] ^ InverseSbox[((ciphertext_ >> 4)&0xf) ^ key]) == diff ) keycount[key]++;
			}
		}
	}
	printf("3번째 블록 4-bit 라운드 키\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");
	/**********************************************#path3*************************************************/

	
	memset(keycount, 0, 16 * sizeof(int));


	/**********************************************#path1*************************************************/
	// #path1, 1번째 블록에 입력 차분
	inputdiff = 0x9000;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++)
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_);
		if (((tmp & 0xf) != 0) && (((tmp>>4)&0xf)==0) && (((tmp>>8)&0xf)==0) && (((tmp>>12)&0xf)==0) ) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[(ciphertext&0xf) ^ key] ^ InverseSbox[(ciphertext_&0xf) ^ key]) == diff ) keycount[key]++;
			}
		}
	}
	printf("4번째 블록 4-bit 라운드 키\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");
	/**********************************************#path1*************************************************/




	// 1번째 블록 키 추측 과정 (경로 3개)
	memset(keycount, 0, 16 * sizeof(int));
	inputdiff = 0x0800; diff = 0x8;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++) // 16^4 평문 쌍 생성
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_); // 암호문 쌍 차분 임시 저장
		if ((((tmp >> 12) & 0xf) != 0) && (((tmp >> 8) & 0xf) == 0) && (((tmp >> 4) & 0xf) == 0) && ((tmp & 0xf) == 0)) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext >> 12) & 0xf) ^ key] ^ InverseSbox[((ciphertext_ >> 12) & 0xf) ^ key]) == diff) keycount[key]++;
				//블록(4-bit) 추측이므로 차분이 4-bit 자리를 넘어선 곳에 존재한다면 해당 비트를 제일 마지막으로 끌고와서 연산한다
			}
		}
	}
	printf("1번째 블록 4-bit 라운드 키\n");
	printf("2번째 블록 1000 차분 입력, 1번째 블록 출력 차분 1000\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");



	memset(keycount, 0, 16 * sizeof(int));
	inputdiff = 0x2000; diff = 0x6;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++) // 16^4 평문 쌍 생성
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_); // 암호문 쌍 차분 임시 저장
		if ((((tmp >> 12) & 0xf) != 0) && (((tmp >> 8) & 0xf) == 0) && (((tmp >> 4) & 0xf) == 0) && ((tmp & 0xf) == 0)) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext >> 12) & 0xf) ^ key] ^ InverseSbox[((ciphertext_ >> 12) & 0xf) ^ key]) == diff) keycount[key]++;
				//블록(4-bit) 추측이므로 차분이 4-bit 자리를 넘어선 곳에 존재한다면 해당 비트를 제일 마지막으로 끌고와서 연산한다
			}
		}
	}
	printf("1번째 블록 4-bit 라운드 키\n");
	printf("1번째 블록 0010 차분 입력, 1번째 블록 출력 차분 0110\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");
	



	memset(keycount, 0, 16 * sizeof(int));
	inputdiff = 0x2000; diff = 0x2;
	for (plaintext = 0x0000; plaintext <= 0xffff; plaintext++) // 16^4 평문 쌍 생성
	{
		plaintext_ = inputdiff ^ plaintext;   // 차분이 inputdiff인 평문 쌍 생성
		Encryption(plaintext, &ciphertext);   // 암호문 쌍 생성
		Encryption(plaintext_, &ciphertext_);
		tmp = (ciphertext ^ ciphertext_); // 암호문 쌍 차분 임시 저장
		if ((((tmp >> 12) & 0xf) != 0) && (((tmp >> 8) & 0xf) == 0) && (((tmp >> 4) & 0xf) == 0) && ((tmp & 0xf) == 0)) { // 키를 추측하고자 하는 블록에 차분 발생 여부 확인 -> 키 추측에 필요한 암호문 쌍 선별과정 
			for (key = 0; key < 16; key++)
			{
				if ((InverseSbox[((ciphertext >> 12) & 0xf) ^ key] ^ InverseSbox[((ciphertext_ >> 12) & 0xf) ^ key]) == diff) keycount[key]++;
				//블록(4-bit) 추측이므로 차분이 4-bit 자리를 넘어선 곳에 존재한다면 해당 비트를 제일 마지막으로 끌고와서 연산한다
			}
		}
	}
	printf("1번째 블록 4-bit 라운드 키\n");
	printf("1번째 블록 0010 차분 입력, 1번째 블록 출력 차분 0010\n");
	printf("key count \n");
	for (i = 0; i < 16; i++) {
		printf(" %x :%4d \n", i, keycount[i]);
	}
	printf("\n");
	// DC table
	//unsigned char inputdiff, outputdiff, X, X_, Y, Y_, count[16]; // 순서대로 입력차분, 출력차분, 평문쌍, 암호문쌍, 출력차분
	/*
	printf("    0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f\n");
	for (inputdiff = 0; inputdiff < 16; inputdiff++)
	{
		memset(count, 0, 16);
		for (X = 0; X < 16; X++)
		{
			X_ = X ^ inputdiff;
			Y = Sbox[X];
			Y_ = Sbox[X_];
			outputdiff = Y ^ Y_;
			count[outputdiff]++;
		}
		printf("%x ", inputdiff);
		if(inputdiff==0)
			for (i = 0; i < 16; i++)printf(" %d ", count[i]);
		else
			for (i = 0; i < 16; i++)printf("  %d", count[i]);
		printf("\n");
	}
	*/
	
	return 0;
}




* 이 페이지는 Node.JS에서 LangGraph로 개발시 우리가 의도한 방향(Agent대체)으로 개발이 가능한지 여부를 체크해본다

* 가능성 체크
>  사용자가 입력한 **Prompt의 의도**를 파악하여 Rag (Github, WebSearch) 에서 검색할지 Rag 없이 LLM 자체적으로 답변할지 판단


**1. enum 정의**
 - 평가자가(LLM) Prompt의 의도를 파악 후 Keyword 중 1개로만 답변하는 enum 정의 (추후 추가 가능)

![image](https://github.com/user-attachments/assets/8461df24-ae04-44c2-b764-3ef65d9782f8)



**2. 평가자용 PromptTemplate 정의**

![image](https://github.com/user-attachments/assets/d4350190-dac5-4678-b745-4bb708b0985b)




**3. 의도 파악이 가능한지 Test**



![image](https://github.com/user-attachments/assets/000d298f-f5af-49f3-adfa-c9af50cac644)

***

![image](https://github.com/user-attachments/assets/62e0d284-dff4-487e-9e1d-0839e35ae15b)


***
![image](https://github.com/user-attachments/assets/0f1db59e-3a49-4a5a-bc5f-586ceae8da0e)



테스트 결과 : 평가자(GPT-4o)가 prompt의 의도를 잘 파악하여 답변을 해주는것을 확인함(타 언어모델은 아직 확인중)**



<BR><BR><BR><BR><BR>


**4. 개발 진행 방향**

평가자가 답변해준 Keyword를 기반으로 Langgraph의 addConditionalEdges 활용하여 어떤 로직으로 흘러갈지 (Rag, Non Rag) 분기가 가능함. 


![image](https://github.com/user-attachments/assets/ee5b186d-ab50-4d82-a44f-34358f1f08d3)




추후 계속 작성



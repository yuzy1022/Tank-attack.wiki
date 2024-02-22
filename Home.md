# Tank Attack
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/749cb7f4-522c-465d-a794-ca2eafd555dd)  
Tank Attack은 필드에서 탱크를 조종하여 적 탱크를 파괴하는 FPS 게임이다.  

# 진행 방식
게임은 웨이브 단위로 진행되며, 10웨이브를 클리어하면 게임에서 승리한다.  
각 웨이브 마다 해당 웨이브 숫자만큼의 적 탱크가 출현한다.  

# 조작 방법
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/568bf8ce-5f27-4fc1-96b7-fd06909924ae)  
W A S D : 이동  
포탄 발사 : 마우스 좌클릭  
포탑 회전 : 마우스 이동  
HEAT포탄 변경 : 1  
HE포탄 변경 : 2  

HEAT 포탄은 기본 포탄으로, 무한으로 쓸 수 있다.  
HE포탄은 폭발범위와 데미지가 HEAT포탄의 2배로, 기본 5개를 가지고 시작한다.  
포탄의 폭발 범위에 자신의 탱크가 있다면 자신의 탱크 또한 데미지를 입는다.  

# 적
적 탱크는 하얀 탱크와 검은 탱크로, 2종류이다.  

![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/668b0b01-531d-431f-a55b-391c928a9ddc)  
하얀 탱크는 검은 탱크보다 이동속도, 체력, 공격속도가 낮은 대신 강한 포탄을 사용하고 사거리가 길다.  

![2024-01-02 16 43 22](https://github.com/yuzy1022/Tank-attack/assets/112682861/7d3995c9-bbec-4925-a0c6-808b989908e0)
검은 탱크는 하얀 탱크보다 이동속도, 체력, 공격속도가 높은 대신 약한 포탄을 사용하고 사거리가 짧다.  

# UI
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/f9f78275-a1c7-48c9-a7a2-623dd2c399ab)  
좌측 상단에서 웨이브, 경과 시간, 남은 적의 수 확인 가능  
우측에서 포탄과 남은 포탄 수 확인 가능  
적과 자신 탱크의 체력 확인 가능  

# 아이템
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/454b335b-b87f-4b2c-8d94-c9151e0a7816)
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/255a4b2f-28a1-48be-920f-44c15a0a8f9b)
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/f3bf84d1-b415-4916-8799-092a2c5b19bd)  
체력 회복, HE포탄, 체력 업그레이드 아이템이 있으며, 플레이어 주변에서 15\~30초 마다 생성된다.  
체력 회복은 maxHP의 1/4 회복, HE포탄은 HE포탄 1개 획득, 체력 업그레이드는 maxHP를 20만틈 증가 후 HP를 회복한다.  

# 엔딩씬
![image](https://github.com/yuzy1022/Tank-attack/assets/112682861/603e3935-8b3d-4cf2-88d5-f19ae8d5f3a8)  
클리어 시간을 표시하고, 클리어 시간이 역대 최단 기록보다 짧으면 기록이 갱신된다.  


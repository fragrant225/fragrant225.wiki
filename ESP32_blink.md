아래 코드를 타이핑 하고 실행합니다..


================================================================================================


int LED_BUILTIN = 2; // 내부 LED에 해당하는 핀 번호 

// 리셋을 누르거나 보드에 전원을 공급할 때 설정 기능이 한 번 실행됨.

void setup() {
  // 디지털 핀 LED 초기화_출력으로 내장됨.
  

https://user-images.githubusercontent.com/100557041/224249648-ad3b4bfb-9a16-47c5-9ad4-7d2a85a960c5.mp4


  pinMode(LED_BUILTIN, OUTPUT);
}

https://user-images.githubusercontent.com/100557041/224249693-2793a470-fa48-4a38-a2ff-2fd410fc701f.mp4


// 루프 기능은 영원히 반복된다
void loop() {
  digitalWrite(LED_BUILTIN, HIGH); // LED를 켭니다(HIGH는 전압 레벨)
  delay(1000);  // 잠깐 기다리다            
  digitalWrite(LED_BUILTIN, LOW); // 전압을 낮게 하여 LED를 끕니다
  delay(1000); // 잠깐 기다리다                    
}

================================================================================================

https://user-images.githubusercontent.com/100557041/224249841-e97f9bcf-c15c-490e-a9d0-3cf3c1d6bb06.mp4



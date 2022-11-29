## 임베디드 하드웨어 실습
> verilog로 하드웨어 설계를 해보기
### 1주차
> <halfadder-다이어그램>

![halfadder](https://user-images.githubusercontent.com/70992615/195103245-a4fface2-6cf8-4713-9927-2232685cb8a0.png)

- halfadder.v, halfadder_tb.v를 실행시키면 위와 같은 결과가 나온다. a와 b가 0일때 반 가산기의 동작을 보면 sum과 cout이 0이 된다. 다음 a=0, b=1일때 sum값은 1이되고 cout즉, 캐리값은 0이 된다. a=1, b=1일 때는 sum=0, cout=10이 되고, a=1, b=0일때 sum=1, cout=0이 되는것을 확인할 수 있다.

> <halfadder-반가산기 결과>

![halfadder_result](https://user-images.githubusercontent.com/70992615/195102997-ba42c61c-8c0e-417f-8004-6b9229f5407d.png)

- 20ns전까지는 아무 입력이 없기 때문에 0에서는 x로 출력이 됩니다. 20ns에서 a와 b가 각각 0이라면 cout과 sum이 0이 되는것을 확인할 수 있고 40ns에서 a=0, b=1일때 cout=0, sum=1이 되는것을 확인할 수 있다. 이후 60ns에서 a와 b둘다 1이라면 cout=1, sum=0이 되는것을 확인할 수 있고 80ns에서 a=1, b=0이라면 cout=0, 
sum=1이 되는것을 확인할 수 있습니다.

> <halfadder-전가산기 다이어그램>

- fulladder.v, fulladder_tb.v파일을 실행시키면 위의 결과처럼 나온다

![fulladder](https://user-images.githubusercontent.com/70992615/195103964-4f60afa5-eb4b-470b-b212-25b0e32b2a11.png)

> <halfadder-전가산기 결과>

- $monitor을 사용하여 Report에서 출력된 값을 비교하였을때 cin, a, b, cout, sum의 순서로 출력되는데, 동일한 값이 나오는 것을 확인할 수 있습니다. 전가산기 동작을 보기 위해 60ns와 120ns를 예로 들어 설명하자면, 60ns에서 cin = 0, a = 1, b = 1일 때 carry = 1, sum = 0이 되는것을 확인할 수 있습니다. 120ns를 확인해보면 cin = 1, a = 1, b = 1일 때 carry = 1, sum = 1이 되는것을 확인할 수 있습니다.

![fulladder_result](https://user-images.githubusercontent.com/70992615/195104284-bd8ba56c-a92d-4a85-add8-fe2b650bc1d6.png)

> <halfadder- 지연시간을 반영한 가산기 설계>

![delay](https://user-images.githubusercontent.com/70992615/195104673-45730a68-0b25-4f09-8783-189758420555.png)

- 1번의 결과와 비교를 했을때, xor게이트에는 3초를, and게이트에는 2초의 지연시간을 부과하여 다이어그램을 보더
라도 sum과 cout의 파형이 동일하지 않고 차이가 나는것을 확인할 수 있습니다. Report에서도 1번의 결과와 다르
게 20ns상에서는 입력이 없기 때문에 cout, sum 둘다 x로 표시가 되게 됩니다. 이후 22ns, 23ns~~ 의 cout과 
sum의 결과들이 각 지연시간에 맞춰 결과가 출력되게 됩니다.

### 2주차
> <2×1 멀티플렉서>

![mux2_4 v](https://user-images.githubusercontent.com/70992615/195106247-7451ec88-29b9-47ac-9277-8be93ff5b2d1.png)

- 파형 편집기를 사용하여 값을 입력하고 결과를 확인했을때, select가 200ns까지 0 즉 false일때, data0이 선택되어 y에 100ns까지는 7이, 200ns까지는 6이 출력되는 모습을 보인다. 이후 select가 400ns까지 1 즉 true일때, data1이 선택되어 y에 300ns까지는 2가, 400ns까지는 3이 출력되는 모습을 볼 수 있습니다.

> <2×1 멀티플렉서>
- (1)에서 설계한 멀티플렉서를 parameter를 사용하여 멀티플렉서의 데이터 비트 수를 지정하여 다른 비트 수에 대해서 재사용될 수 있도록 수정

![mux2_4_ 수정](https://user-images.githubusercontent.com/70992615/195106356-d34874d3-099d-4d01-af52-012fa5dbfecc.png)

- 수정된 mux2_4.v, mux2_4_tb.v을 실행시키면 위와 같은 결과가 나온다. select가 80ns까지 0일때 y1에는 data0_1이 선택되고, y2에는 data0_2가 선택됩니다. 80ns이후 select가 1이 될 때, y1에는 data1_1이, y2에는 data1_2가 선택되는 동작을 볼 수 있습니다

> <비교기>

![비교기](https://user-images.githubusercontent.com/70992615/195106704-247378b8-e835-4d74-97d6-e984e729df8f.png)

- comparator2.v, combine.v, comparator1.v를 전부 실행시켜 보면 위와 같은 결과가 나온다. a = 0, b = 0 or a = 1, b = 1일때, gt = 0, lt = 0 eq = 1이 되어 동일하다는 결과가 나오게 됩니다. a = 1, b = 0일때 a가 더 크기 때문에 gt = 1, lt = 0, eq = 0이 되며 a = 0, b = 1일때는 eq 빼고 동일한 결과가 나옵니다.

> <고급 연산자를 사용한 비교기 설계_CMP>

![cmp](https://user-images.githubusercontent.com/70992615/195108215-1b243263-0adb-40d7-b64b-e01bc49cfa46.png)

- A = 0, B = 0 or A = 1, B = 1일때 eq = 1이 되어 둘이 같다는 결과를 나타냅니다. A = 1, B = 0일때 A가 더 크기 때문에 gt = 1, lt = 0이 되며 A = 0, B = 1일때 A가 더 작기 때문에 lt = 1, gt = 0이 되게 됩니다. 위의 2.3의 결과와 같습니다.

### 3주차
> <D래치 – dataflow model 설계>

![d_latch](https://user-images.githubusercontent.com/70992615/204460286-f41cac81-f639-432d-846d-175b85d2bfe5.png)

> <D래치 – behavioral model 설계>

![d_latch_behavoir](https://user-images.githubusercontent.com/70992615/204460461-87ad731b-eabe-42cb-9ce7-4e74f7d64b44.jpg)

> <동기 dff_a.v>

![diff_a](https://user-images.githubusercontent.com/70992615/204460593-7d8505de-8071-4892-9898-453d763c63f0.png)

> <비동기 dff_a.v>

![diff_s](https://user-images.githubusercontent.com/70992615/204460605-55d5b04c-27ee-4b23-a172-d3f7456095c9.png)
- 동기와 비동기의 차이는 다음과 같다. 동기에는 동시에 일어나기 위해 폴링엣지를 set과 reset에 하고 clik을 나이징엣지일때 하여 d플립플롭은 reset이 0일 때 q는 0이고 set이 0일 때 q는 1이다 그리고 둘다 1일 때 data가 q값이 된다. 하지만 비동기에는 clik에만 나이징 엣지로 하여 다음과 같은 결과를 나오게 하였다.

> <shift4.v>

- **결과:** blocking은 요청한 작업을 마칠 때까지 계속 대기한다. 즉시 return한다.그리고 return 값을 받아야 끝난다. Thread 관점으로 본다면, 요청한 작업을 마칠 때까지 계속 대기하며 return 값을 받을 때까지 한 Thread를 계속 사용/대기 한다. non-blocking요청한 작업을 즉시 마칠 수 없다면 즉시 return한다.즉시 리턴하지 않는다. Thread 관점으로 본다면, 하나의 Thread가 여러 개의 IO를 처리 가능하다.

> <shift4_nb.v>

![shift_nb](https://user-images.githubusercontent.com/70992615/204461138-1303e2d4-8f36-478b-8513-6d9f893b0925.png)

> <shilft 결합연산자 사용 설계>

![shift4](https://user-images.githubusercontent.com/70992615/204461292-0b25cbdb-ffc5-4c76-b2a5-f155ffd1482f.png)
- 결합연산자는 중괄호 {}를 사용하여 ABCDE를 넣어 DCBA와 EDCB를 하나로 결합하여 shift 연산자를 설계할 수 있다. 결합연산자를 사용하는 이유는 작은 bit를 사용하여 연산을 하지만, 큰 bit를 사용할 때 연산할 때 많은 작업을 해야하므로 중복연산자를 사용하여 반복되는 데이터를 채워줘 좀더 쉽게 연산을 할 수가 있다

### 4주차

> <encoder 2X4>

![encoder 2X4](https://user-images.githubusercontent.com/70992615/204461717-8919bbed-05af-4451-978b-30b8c8f0d038.png)

> <encoder 2X4_case>

![encoder 2X4_case](https://user-images.githubusercontent.com/70992615/204461772-d101773e-c089-417b-a590-8973c03f7ba2.png)
- case문은 값을 비교할 때에 0, 1, x, z를 정확하게 비교하고 casex문은 x와 z를 don't care로 처리하며 0, 1은 정확하게 비교한다.

> <majority_4b>

![majority_4b](https://user-images.githubusercontent.com/70992615/204461986-03c3f5ca-0378-459e-bd7f-b68913326cf5.png)

> <majority>

![majority](https://user-images.githubusercontent.com/70992615/204462057-accdd0fd-85b3-4144-8a23-b9bed3b7fdb5.png)

### 5주차

> <7-segment LED 디코더 구현>

![0 1](https://user-images.githubusercontent.com/70992615/204506082-79417ecf-2d38-49d9-96ed-60c309c192e8.png)
![0 2](https://user-images.githubusercontent.com/70992615/204506099-4132b73d-2b7f-48d5-8688-803a1b80c4f5.png)


> <7-segment LED  16진수 1자리 수(0-9, A-F)를 표시>

![0 1](https://user-images.githubusercontent.com/70992615/204507245-920f993e-ef86-4290-92ed-54206c9ed724.png)
![0 2](https://user-images.githubusercontent.com/70992615/204507250-a167d118-e7d6-41fa-a1ca-87c1f0b802b2.png)
![0 3](https://user-images.githubusercontent.com/70992615/204507266-d26e3a32-1378-468d-a383-5ec5831de0c7.png)

> <4비트 카운터 설계>

![counter4](https://user-images.githubusercontent.com/70992615/204463352-3c8f7e32-a63f-4476-817e-b8b8c1c4ea00.png)
- 결과
![0 1](https://user-images.githubusercontent.com/70992615/204509755-f274d4bd-eff3-458a-80c4-631e4102fd35.png)
![0 2](https://user-images.githubusercontent.com/70992615/204509761-610838a8-d269-44e8-958b-7f9dec3b2a0a.png)


> <4연속 1입력 검출회로>

![KakaoTalk_20221108_223944842](https://user-images.githubusercontent.com/70992615/204510644-6edd498b-dc6b-4683-8452-7e550af81709.png)

### 6주차
> <4비트 가감산기 설계 : 덧셈, 뺄셈 연산자를 사용한 구현>

![addsub](https://user-images.githubusercontent.com/70992615/204464789-a5b292a3-8079-4e66-b25e-f816f71fe86e.png)

> <4비트 가감산기 설계 : 동작적 모델>

![addsub2](https://user-images.githubusercontent.com/70992615/204464847-229bfb5e-b2b4-4017-8463-b8526e8e8101.png)

> <클록 주파수 분주기 설계: counter25>

![4](https://user-images.githubusercontent.com/70992615/204465270-e2ecbfed-6bde-407a-a8a3-89d2bae5ac89.png)
![1](https://user-images.githubusercontent.com/70992615/204465277-b021e396-b137-45c6-8d68-2f40481f6742.png)
![2](https://user-images.githubusercontent.com/70992615/204465281-6ab3e333-623e-4adc-99ec-dc3f87860edd.png)
![3](https://user-images.githubusercontent.com/70992615/204465285-debc8712-2114-4a2f-9107-197ac3a032ae.png)

### 7주차
> <부호있는 곱셈>
- 시뮬레이션
![datapath](https://user-images.githubusercontent.com/70992615/204536009-414aa7da-42be-4919-bd72-905a1b76e311.png)

-동작
![datapath_re](https://user-images.githubusercontent.com/70992615/204536049-250530b1-a0dd-4468-8b6e-57eb42c4636e.png)


> <부호없는 곱셈>
- 시뮬레이션
![counter](https://user-images.githubusercontent.com/70992615/204537050-ae95469c-d9f1-4ba7-b1dd-4e823815e904.png)

- 동작
음수×음수 [1110 × 1010]
![1110X1010](https://user-images.githubusercontent.com/70992615/204536640-181e8a53-0331-4c96-bc9a-e0cbb400d45b.png)

음수×양수 [1110 × 0011]
![1110X0011](https://user-images.githubusercontent.com/70992615/204536606-893f626f-214e-4bf4-8599-0593ee128091.png)

양수×음수 [0110 × 1010]
![0110X1010](https://user-images.githubusercontent.com/70992615/204536785-81a2c47f-2833-46fb-b518-ac5bd7ca9915.png)

양수×양수 [0010 × 0011]
![0010 × 0011](https://user-images.githubusercontent.com/70992615/204536862-9b16894c-877d-4682-9fa1-1cd4839af259.png)

> <통합곱셈기 >
- 동작
unsigned [1011 × 1011]
![unsigned  1011 × 1011](https://user-images.githubusercontent.com/70992615/204537671-cdbc7239-434a-4a19-aab9-cd1b69ef0313.png)

signed [1011 × 1011}
![signed  1011 × 1011}](https://user-images.githubusercontent.com/70992615/204537749-f0616f1e-5c22-49b8-bc56-c5d0d605c458.png)


### 8주차
> <부호있는 나눗셈>
- 시뮬레이션
![div](https://user-images.githubusercontent.com/70992615/204533587-5235f16e-2271-4ed0-b9f7-795bb95d245b.png)
- 동작

![div_Re](https://user-images.githubusercontent.com/70992615/204533637-f18b846f-21a5-4fae-b72f-41db41b4b447.png)

> <부호없는 나눗셈>

- 시뮬레이션
![sdiv](https://user-images.githubusercontent.com/70992615/204533824-886dcaf4-e296-468e-9a3f-ccebe572a36f.png)
- **차이점** :부호있는 나눗셈은 제수와 피제수의 부호를 기억하고 이 부호들이 다른 경우에는 몫을 음수화한다. 그리고 부
호없는 나눗셈은 나눗셈에서는 다음 단계를 수행하기 전에 뺄셈한 결과의 부호를 알아야 하기 때문에 곱셈과 같
이 많은 수의 덧셈기를 사용해 속도를 빠르게 할 수 없다

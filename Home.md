#### 임베디드 하드웨어 실습
> verilog로 하드웨어 설계를 해보기
### 1주차
> <halfadder-다이어그램>

![halfadder](https://user-images.githubusercontent.com/70992615/195103245-a4fface2-6cf8-4713-9927-2232685cb8a0.png)

- a와 b가 0일때 반 가산기의 동작을 보면 sum과 cout이 0이 된다. 다음 a=0, b=1일때 sum값은 1이되고 cout즉, 캐리값은 0이 된다. a=1, b=1일 때는 sum=0, cout=10이 되고, a=1, b=0일때 sum=1, cout=0이 되는것을 확인할 수 있다.

> <halfadder-반가산기 결과>

![halfadder_result](https://user-images.githubusercontent.com/70992615/195102997-ba42c61c-8c0e-417f-8004-6b9229f5407d.png)

- 20ns전까지는 아무 입력이 없기 때문에 0에서는 x로 출력이 됩니다. 20ns에서 a와 b가 각각 0이라면 cout과 sum이 0이 되는것을 확인할 수 있고 40ns에서 a=0, b=1일때 cout=0, sum=1이 되는것을 확인할 수 있다. 이후 60ns에서 a와 b둘다 1이라면 cout=1, sum=0이 되는것을 확인할 수 있고 80ns에서 a=1, b=0이라면 cout=0, 
sum=1이 되는것을 확인할 수 있습니다.
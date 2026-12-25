## 前言

模拟赛怎么没过，居然没时间了，还好 T2 的 $40$ 分可以挽回颜面。

## 题目分析

部分分：$k=1,p=2$ 都比较简单。

所以直接考虑 $k=2$。

经过精心构造发现（其实我一开始没发现，我绕远了）：$p^2$ 个数可以分成 $p$ 组，这些组都连起来。接下来需要给组之间连边。考虑串糖葫芦一样的把每个组对应的位置连起来，但是这样显然不能构成完全图。为了让每个边都连上，我们不能只 $i_1\to i_2 \to \dots i_{x}$ 连成图，我们还需要把 $i_1$ 和所有 $i_2+t$ 连起来。但这样会重复一大片，由于一共连 $p$ 组，直接把第一组拆了即可。

对于 $k\ne 2$，直接分 $p$ 组，组内递归完成，组之间也是和上面一样的策略。

时间复杂度 $O(n^2)$，因为每次递归到的每个位置都会有效输出东西。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int p,k,pwp[11];
void calc(int k,int x){
    if(k==1){
        for(int i=0;i<p;i++)
            print("{} ",x+i);
        println("");
        return;
    }
    int pw=pwp[k-1];
    for(int i=0;i<p;i++)
        calc(k-1,x+i*pw);
    for(int i=0;i<pw;i++){
        for(int j=0;j<pw;j++){
            for(int k=1;k<p;k++)
                print("{} ",x+k*pw+(j+i*k)%pw);
            println("{}",x+i);
        }
    }
    return;
}
string program(){
    cin>>p>>k;
    pwp[0]=1;
    for(int i=1;i<=k;i++)
        pwp[i]=pwp[i-1]*p;
    println("YES");
    calc(k,0);
	return"H17";
}
string H17=program();
int main(){
	return 0;
}
```

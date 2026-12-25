逆天随机化题。

考虑这样一个过程：维护可能的答案集合 $S$，每次选择其中一个点 $p$，并将 $S$ 中 $p$ 连向的点删去。

由于此时剩下的点到删去的点的路径长度最多只有 $2$，故可以找出不超过 $2$ 步的起点。而若只需 $1$ 步，则形如一个点连向其他所有点，容易发现也是对的。于是这个做法的正确性没有问题。

考虑随机一个 $p$ 的顺序做，那么每次期望删去一半的点，总询问次数期望为 $2n$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
// #include "altar.h"
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
using namespace std;
constexpr int N=305;
mt19937 rng(time(0));
int a[N];
bool rem[N];
bool sense(int i,int j);
int altar(int n){
	rep(i,1,n)a[i]=i,rem[i]=0;
	rep(i,1,n)swap(a[i],a[rng()%i+1]);
	rep(i,1,n){
		if(rem[a[i]])continue;
		rep(j,1,n)if(j!=a[i]&&!rem[j])rem[j]=sense(a[i],j);
	}
	rep(i,1,n)if(!rem[i])return i;
	return -1;
}
/*
g++ grader.cpp A.cpp -o A.exe -O2 --std=c++14 -lm
A.exe
*/
```
:::

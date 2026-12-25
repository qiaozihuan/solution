给个奇异搞笑双 $\log$ 扫描线做法。

首先总的 $\text{SG}$ 值是每堆石子大小的 $\text{SG}$ 值异或起来，所以我们只需要对于每种大小预处理出其 $\text{SG}$ 值即可快速回答每次询问。 

假设石子堆可以随便分，一个石子堆的大小为 $n$，其 SG 值为 
$$\text{SG}(n)=\operatorname{mex}_{s_k}\{\operatorname{xor}_{i=1}^k\text{SG}(s_i)\}$$

上面式子中的 $s_k$ 表示一种将 $n$ 个石子划分为 $k$ 堆，第 $i$ 堆个数为 $s_i$ 的方案。其中 $\sum_{i=1}^ks_i=n$。

本题中的划分方式比较特殊，可以如此刻画：

![](https://cdn.luogu.com.cn/upload/image_hosting/ugvui7kc.png)

其中灰色部分为原来的石子堆中的所有石子，每一个灰色的列代表新生成的一堆石子。有

$$\text{SG}(n)=\begin{cases}0&n=1\lor n<F\\\operatorname{mex}_{W=2}^n\{\operatorname{xor}_{i=1}^W\text{SG}(H-1+[i-1\le (n-1)\bmod W])\}& \text{otherwise.}\end{cases}$$

不难发现对于某一对 $H$ 和 $W$，括号的下半部分取值只与 $(n-1)\bmod W$ 与 $W-(n-1)\bmod W$ 的奇偶性有关，也就是说对于某一对相同的 $H$ 和 $W$ 和许多不同的 $n$，上述式子的取值可能全部是相同的！

事实证明上述式子的不同取值只有 $3$ 种，分别是 $0$ 和 $n\bmod W$ 是奇数/偶数的情况。

我们枚举每一对可能的 $H$ 和 $W$，分类讨论上述三种情况。这对 $H$ 和 $W$ 仅有 $O(n\log n)$ 种。把式子写出来后发现转移 $\text{SG}(n)$ 时只需要用到 $0\sim n-1$ 的 $\text{SG}$ 值，可以直接扫描线维护。


```cpp
#include"bits/stdc++.h"
using namespace std;
const int maxn = 200010;
int N=100000,T,F,Sz,A,C,Sg[maxn],ap[2][maxn];
struct Erduologn{int A,B;bool W;};
vector<Erduologn>e[maxn];
inline void Johnseloy(int H,int W){
	int S=(H-1)*W;
	if(W&1)e[S+2].push_back({0,H-1,1}),e[S+W+2-(W%2)].push_back({0,H-1,0});
	e[S+1].push_back({H,(W%2?0:H-1),1});
	e[S+W+1+(W%2)].push_back({H,(W%2?0:H-1),0});
}
set<int>s[2];
int main(){
	cin>>T>>F;
	for(int i=1;i<=N;i++)
		for(int j=2;j<=N&&i*j<=N;j++)
			Johnseloy(i,j),C++;
	for(int i=0;i<=N;i++)for(int j=0;j<=1;j++)s[j].insert(i);
	for(int i=1;i<=N;i++){
		for(auto [A,B,w]:e[i]){
			if(!w&&!(--ap[i&1][Sg[A]^Sg[B]]))s[i&1].insert(Sg[A]^Sg[B]);
			else if(w&&!(ap[i&1][Sg[A]^Sg[B]]++))s[i&1].erase(s[i&1].find(Sg[A]^Sg[B]));
		}
		if(i>1&&i>=F)Sg[i]=*s[i&1].begin();
	}
	while(T--){
		cin>>Sz,A=0;
		for(int i=0,Y=0;i<Sz;i++)cin>>Y,A^=Sg[Y];
		putchar('0'+(A>0)),putchar(' ');
	}
}
```

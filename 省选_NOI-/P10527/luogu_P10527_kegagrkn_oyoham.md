### Problem
每次选择两个数并删去，然后插入两数之差，直至最后一个数，最小化这个数。  
### Solution
考虑分成两组，每次从两组中选择并将结果插入大的那一边，这样最后的答案即为两组之和的差值。

考虑设 $f_{i,j}$ 为分前 $i$ 个数，能否使差为 $j$，有 $f_{i,j}=f_{i-1,|j-a_i|}\vee f_{i-1,j+a_i}$，答案即为 $\min\limits_{f_{n_i}=1}^{}i$。

考虑第二维的长度为 $L$，时间复杂度为 $O(nL)$。

上述做法发现转移可以用 bitset 优化，时间复杂度可为 $O(\frac{nL}{w})$，但要注意细节！原本 $f_{i-1,|j-a_i|}$ 部分要分开来做，$j\le a_i$ 要另外转移。

但是这样是过不了的，因为可能出题人构造的数据中有一连串分到一组，导致正常做时 $L$ 要开的很大，我们可以考虑随机化原数组，这样两组元素分布较平均，让 $L$ 在一定范围内可过。

分析复杂度可知 $L$ 可以取 $3\times 10^6$ 左右，代码中取 $3.5\times10^6$ 并用滚动数组优化。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int ll
#define aF(begin,end,step,name) for(int name=begin;name<=end;name+=step)
#define oF(B,E,N) aF(B,E,1,N)
#define af(B,E,S) aF(B,E,S,i)
#define of(B,E) af(B,E,1)
#define tF(E,N) oF(1,E,N)
#define tf(E) of(1,E)
#define nF(N) tf(n,N)
#define nf() tf(n)
inline ll read(){
	ll x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48){
		if(c==45) f=-1;
		c=getchar();
	}
	while(c<58&&c>47){
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(ll x){
	if(x<0ll) putchar(45),x=~x+1;
	if(x>9ll) write(x/10);
	putchar(x%10|48);
}
bitset<3500000>situ[2];
int n=read();
int a[114514];
signed main(){
	situ[0][0]=1;
	nf() a[i]=read();
	random_shuffle(a+1,a+n+1);//WA on #4 的注意了!!! 
	nf(){
		int v=a[i];
		situ[i&1]=(situ[i&1^1]<<v)|(situ[i&1^1]>>v);
		oF(0,v,j) situ[i&1][j]=situ[i&1][j]|situ[i&1^1][v-j];//另外转移
	}
	of(0,114514) if(situ[n&1][i]) return write(i),0;
}
```

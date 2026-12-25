这题我的代码跑了 1.34s，~~应该是全谷最劣解~~。

这里记 $\max(a_i)=V$。

首先，能想到一个暴力做法。

暴力枚举装饰子集是什么，然后使用 DP 对划分计数，复杂度高达 $O(2^nn^3)$，可以得到 5pts。

具体的，记 $f_i$ 表示只考虑 $a_1$ 到 $a_i$ 的答案，每次暴力枚举从哪转移即可。

考虑如何优化，设 $a$ 有两个数 $x,y$ 满足 $x|y=y$，则有 $y$ 的那一段的装饰子集不可能有 $x$，进而可得枚举的装饰子集中不应出现 $x$。

类似的，若 $a$ 不存在 $y$ 满足 $x|y=y$，则必然存在一段的装饰子集有 $x$，进而可得枚举的装饰子集中应出现 $x$。

综上，可以唯一确定装饰子集。

下面考虑优化 DP。

你发现 $x|y=y,y|z=z\Rightarrow x|z=z$。可得如果段 $[l,r]$ 的装饰子集是我们枚举的那个，则 $[l-1,r]$ 和 $[l,r+1]$ 的装饰子集也是我们枚举的那个。

这告诉我们在 DP 中，可以转移到 $i$ 的位置 $j$ 构成一段从 1 开始的区间，直接前缀和优化即可。

求装饰子集可以用高维后缀和，求最靠右的 $j$ 可以用链表维护 $a_i$ 相同的位置，再从后往前扫一遍即可，当然也可以写 set。

代码（用 set 实现，$O(n\log n+V\log V)$）：


```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mk make_pair
#define fi first
#define se second
using namespace std;
const int N=3e6+19,mod=1e9+7;
int f[N],g[N];
int t[N*2+1],s[N*2+1];
int a[N];
int n;
bool c[N*2+1];int cnt=0;
int nxt[N],hd[N];
int main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) t[a[i]]++,s[a[i]]++;
	int V=1<<22;
	for(int i=0;i<22;i++){
		for(int j=0;j<V;j++){
			if((j>>i)&1) s[j-(1<<i)]+=s[j];
		}
	}
	for(int i=0;i<V;i++){
		if(t[i]!=0&&t[i]==s[i]) c[i]=1,cnt++;
	}set<int> q;
	f[0]=1;g[0]=1;
	for(int i=1;i<=n;i++){
		nxt[i]=hd[a[i]];hd[a[i]]=i;
	}
	for(int i=1;i<=n;i++){
		//cout<<cnt<<' '<<q.size()<<endl;
		if(c[a[i]]) q.erase(nxt[i]),q.insert(i);
		if(q.size()==cnt){
			f[i]=g[*q.begin()-1];
		}g[i]=(g[i-1]+f[i])%mod;
	}cout<<f[n]; 
    return 0;
}
```

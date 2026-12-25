轻松读题艰难数数，神秘 RE 迷惑调题，苦战一下午，离奇 AC。

题意很明确，我们考虑做法。

思路历程：

考虑 $f_x$ 表示处理到 $x$ 时候的答案，但是考虑到你向左向右都有可能通过爆炸影响到 $x$，这是不好想并且不太好做的。

那我们只考虑从左到右的一部分呢？

不妨钦定 $f_x$ 表示不选 $x$ 的时候的方案数，那么若存在一个最大的 $v$ 满足 $v<x$，使得引爆 $v$ 能引爆 $x$，那我们能得到引爆 $v$ 到 $x$ 之间的任意一个，都不会波及到这两个位点。

对于每个 $x$ 找到 $v$ 可以单调栈做，然后 $f_x$ 更新有 

$$f_x=\sum_{j=v+1}^{x-1} f_j$$

这个东西我们随便用个数据结构就处理了，树状数组比较方便，优先考虑。

然后进行回顾。

检查之后发现很对，交上去 RE？

哦怎么开到了 $10^{18}$，好吧看来我们初始化要大一点。

经过微调之后结束。

### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int M=LONG_LONG_MAX/2;
const int mod=1e9+7;
int n;
int p[400005];
int r[400005];
int L[400005];
int R[400005];

int s[400005];
int tot;

int f[400005];

vector<int>g[500005];


struct node{
	int tree[400010];
	inline int lowbit(int x){
		return x&(-x);
	}
	inline void add(int p,int x){
		for (int i=p;i<=400005;i+=lowbit(i)){
			tree[i]+=x;
			tree[i]%=mod;
			tree[i]+=mod;
			tree[i]%=mod;
		}
	}
	inline int ask(int p){
		int res=0;
		for (int i=p;i;i-=lowbit(i)){
			res+=tree[i];
			res%=mod;
			res+=mod;
			res%=mod;
		}
		return res;
	}
}t;

signed main(){
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>p[i]>>r[i];
	}	
	f[0]=1;
	t.add(1,1);
	p[0]=-M;
	p[n+1]=M;
	r[0]=2*M;
	r[n+1]=2*M;
	
	s[1]=0;
	tot=1;
	for (int i=1;i<=n;i++){
		int ll=1;
		int pos=1;
		int rr=tot;
		while (ll<=rr){
			int mid=(ll+rr)/2;
			if (p[s[mid]]+r[s[mid]]>=p[i]){
				pos=mid;
				ll=mid+1;
			}
			else{
				rr=mid-1;
			} 
		}
		L[i]=s[pos];
		while (p[s[tot]]+r[s[tot]]<=p[i]+r[i]){
			tot--;
		}
		s[++tot]=i;
	}
	for (int i=0;i<=tot;i++){
		s[i]=0;
	}
	s[1]=n+1;
	tot=1;
	for (int i=n;i;i--){
		int ll=1;
		int pos=1;
		int rr=tot;
		while (ll<=rr){
			int mid=(ll+rr)/2;
			if (p[s[mid]]-r[s[mid]]<=p[i]){
				pos=mid;
				ll=mid+1;
			}
			else{
				rr=mid-1;
			} 
		}	
		R[i]=s[pos];
		while (p[s[tot]]-r[s[tot]]>=p[i]-r[i]){
			tot--;
		}
		s[++tot]=i;
	}
	for (int i=1;i<=n;i++){
		g[R[i]].push_back(i);
	}
	for (int i=1;i<=n+1;i++){
		f[i]=(t.ask(i)-t.ask(L[i])+mod)%mod;
		for (int j=0;j<g[i].size();j++){
			int x=g[i][j];
			t.add(x+1,-f[x]);
		}
		t.add(i+1,f[i]);
	}
	cout<<f[n+1];	
	return 0;
}
```

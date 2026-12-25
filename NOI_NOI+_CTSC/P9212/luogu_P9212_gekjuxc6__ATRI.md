比较模板的根号分治。

---

把询问在序列上拆成 $[1,r]-[1,l-1]$ 的形式然后直接上扫描线。

接下来对模数根号分治，阈值设为 $T$。

首先我们有一种暴力，即暴力维护模 $m$ 意义下的每个数的个数，然后在询问时暴力枚举。  
对于 $m \le T$ 这样做，时间复杂度为  $O(nT+qT)$。

接下来考虑 $m > T$ 的情况，显然是要直接枚举 $m$ 的倍数。  
我们先对 $x$ 和 $y$ 的大小关系分类讨论（模 $m$ 意义下）：

- $x = y$，不存在任何满足条件的数。
- $x < y$，要么 $a + x < a + y < m$，要么 $m \le a + x < a + y$，变成求模 $m$ 意义下值在 $[0,m - y - 1] \cup [m - x,m - 1]$ 范围的数的个数。
- $x > y$，一定有 $a + y < m \le a + x$ ，变成求模 $m$ 意义下值在 $[m - x,m - y - 1]$ 范围的数的个数。

暴力枚举 $m$ 的倍数，每次询问值域上的区间和，一共有 $\frac{np}{T}$ 个这样的询问。但是做扫描线时，只有 $n$ 次单点修改。很容易想到利用分块维护值域上的前缀和来平衡复杂度，做到 $O(\sqrt{n})-O(1)$ 的修改查询。复杂度为 $O(\frac{nq}{T} + n\sqrt{n})$。

复杂度为 $O((n+q)T+\frac{nq}{T} + n\sqrt{n})$，当 $T = \sqrt{\frac{nq}{n+q}}$ 时有最优复杂度 $O(\sqrt{(n+q)nq}+n\sqrt{n})$，大约是 $O(q\sqrt{n} + n\sqrt{n})$。

代码比较好懂。

::::success[code]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define fi first
#define se second
#define inf 2000000000
#define mod 998244353
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}

int n,q;
int B;
int a[200010];

int ans[500010];

struct Q{int x,y,p,opt,id;};
vector<Q> qs[200010];
int t;
int s[400][100010];

int b[200010],tag[1010],bel[200010];

inline void add(int x){
	int R=bel[x]*B;
	for(int i=x;i<=R;i++)b[i]++;
	for(int i=bel[x]+1;i<=t*2;i++)tag[i]++;
}
inline int qry(int x){
	if(x<=0)return 0;
	return b[x]+tag[bel[x]];
}
int V=0;
signed main(){
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
	n=read(),q=read();
	for(int i=1;i<=n;i++)a[i]=read(),V=max(V,a[i]);
	B=sqrt(V);
	for(int i=1;i<=q;i++){
		int l=read(),r=read(),x=read(),y=read(),m=read();
		x%=m,y%=m;
		if(x^y)qs[l-1].push_back({x,y,m,-1,i}),qs[r].push_back({x,y,m,1,i});
	}
	for(int i=1;i<=V*2;i++)bel[i]=(i-1)/B+1;
	t=(n-1)/B+1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=B;j++)s[j][a[i]%j]++;
		add(a[i]+1);
		for(int j=0;j<qs[i].size();j++){
			Q w=qs[i][j];
			if(w.p<=B){
				for(int e=0;e<w.p;e++)if((e+w.x)%w.p<(e+w.y)%w.p)ans[w.id]+=s[w.p][e]*w.opt;
			}
			else {
				for(int e=0;e<=V;e+=w.p){
					if(w.x<w.y)ans[w.id]+=(qry(w.p-w.y+e)-qry(e)+qry(e+w.p)-qry(e+w.p-w.x))*w.opt;
					else ans[w.id]+=(qry(w.p-w.y+e)-qry(w.p-w.x+e))*w.opt;
				}
			}
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return 0;
}


```

::::

---
差点忘了，魔裁好玩，来玩魔裁。

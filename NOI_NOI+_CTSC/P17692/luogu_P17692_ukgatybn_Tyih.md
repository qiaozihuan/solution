# Solution

感谢 @[梦见云月](https://www.luogu.com.cn/user/920947) 大神提供的思路。

主要是发现 [梦见云月](https://www.luogu.com.cn/user/920947) 大神的思路可以优化到 $\mathcal{O}(n)$，然后就写一篇题解讲一下（其实优化非常简单，但是可以有效的防止被卡常）。

首先先将数从大到小插入到序列中，然后如果插入两边则只对一侧有贡献，插入中间则会对这个数的两侧造成贡献。

然后每一次选择可以贪心的选择一个尽量大的贡献加入，及满足加入的贡献 $\le k$ 且 $\ne k-1$。

用链表维护插数的过程。然后对于每一个贡献可以用 set 从大到小排序选择。

但其实用 set 没有任何必要。会发现每一次加入到贡献都是单调不增的，因此可以直接用一个队列动态维护，每一次都弹出所有比 $k$ 大的数。

不过有一点，当队列中最大数是 $k-1$ 时，我们显然是不能选择的。不过由于不存在 $1$ 的的贡献，所以之后 $k-1$ 也不会造成贡献，直接弹出就好了。

复杂度 $\mathcal{O}(n)$，非常好写。

# Code

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=2e6+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H{
	int n;
	ll k;
	PII q[N<<1];//val, pos
	int fr,tl;
	int tot;
	struct node{
		int pre,nxt,val;
	}a[N];
	void init(){
		a[0]={0,n+1,0};
		a[n+1]={0,0,0};
		fr=1,tl=0;tot=0;
	}
	void insert(int u,int x){
		int nt=a[u].nxt;
		a[++tot]={u,nt,x};
		if(nt<=n) q[++tl]={x,tot};
		if(u) q[++tl]={x,u};
		a[u].nxt=tot;
		a[nt].pre=tot;
	}
	void solve(){
		cin>>n>>k;
		init();
		insert(0,n);
		for(int i=n-1;i>=1;i--){
			while(fr<=tl){
				auto [val,pos]=q[fr];
				if(val>k || val==k-1) fr++;
				else break;
			}
			if(fr>tl){
				insert(0,i);
				continue;
			}
			auto [val,pos]=q[fr++];
			k-=val;
			insert(pos,i);
		}
		if(k>0){
			cout<<-1<<"\n";
			return ;
		}
		int now=a[0].nxt;
		for(int i=1;i<=n;i++){
			cout<<a[now].val<<" ";
			now=a[now].nxt;
		}
		cout<<"\n";
	}
	int main(){
		int T,c;cin>>T>>c;
		while(T--) solve();
		return 0;
	}
}
int main(){	
	freopen("1.in","r",stdin);
	freopen("1.out","w",stdout);
	IOS;H_H::main();
	return 0;
}
```

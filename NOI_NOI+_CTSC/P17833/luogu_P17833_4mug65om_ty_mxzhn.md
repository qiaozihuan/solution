题意：数轴上有 $n$ 个点，两个点能互相到达当他们的距离 $\le d$，问有多少种点对 $(u,v)$ 使得 $u$ 到 $v$ 有恰好两条最短路。$n\le 2\times 10^6$。

思考 B 性质，有一个点可以到所有点。发现类似定长分块。往定长分块去想。但是普通的定长分块不好做。

容易观察到一个优美的性质：我们把整个序列分成若干段，使得 $i$ 段的点一定能到 $i+1$ 段，一定到不了 $i+2$ 段。这实际上就是原图的 bfs 序。

分层方法就是把能到第 $n$ 个点的分一段，然后取这一段的最左边的点，能到这个点的再分一段。

那么一条最短路一定是不断跳到下一层，然后有可能要在最后一层跳一步。

分类讨论，首先有最后一层是否需要跳的两种情况，如果最后一层需要跳，那么有三种情况：

+ 最后一层只能到一个点，这个点跳一步到 $v$。这种情况需要结合下面的“多的最短路在中间出现”。
+ 最后一层只能到两个点，这两个点跳一步到 $v$。
+ 最后一层只能到一个点，但是上一层跳到最后一个点，也能跳到 $v$。

还有一种情况是多的那个最短路在中间出现：

+ 钦定中间两条最短路分别采用了 $a,b$ 两个点，两个点上下延伸时，每一步也只有一种跳法。

已经可以做了，设 $a_u$ 表示 $u$ 左侧有多少个点到 $u$ 只有一种跳法，且最后一步刚好到 $u$，且每一步都是跨层的。转移时考察点 $v$，如果 $v$ 刚好能到 $u$，则加上 $v$ 自己的贡献，然而此时，如果 $u$ 并不是刚好能到 $v$，则不能加上 $a_v$ 的贡献，不然就会有两种跳法。另一个方向同理。

+ 最后一层只能到两个点，这两个点跳一步到 $v$。
+ 最后一层只能到一个点，但是上一层跳到最后一个点，也能跳到 $v$。

这两种情况要区分层数是否 $>2$。如果层数 $>2$ 则会有额外的要求。具体看代码。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

namespace tymxz{
	const int N=2e6+7;
	typedef long long ll;
	int n;
	ll d;
	ll x[N];
	int f1[N],f2[N],dp[N];
	int fir[N],las[N],mx;
	int c1[N],c2[N];
	int d1[N],d2[N],h[N];
	vector<int> g1[N],g2[N];
	ll ans;
	void solve(int c){
		if(c==mx) return;
		for(int i=fir[c]+1;i<=las[c];i++){
			if(i>fir[c]+1&&f1[i]==fir[c]){
				ans+=c2[fir[c]+1];
				if(f2[fir[c+1]]==fir[c]+1) ans+=d2[fir[c+1]];
			}
			if(f1[i]==las[c+1]){
				if(f1[las[c+1]]==fir[c+1]) ans+=d2[fir[c]];
				else ans+=c2[fir[c]];
			}
		}
	}
	void subt(){
		cin>>n>>d;
		for(int i=1;i<=n;i++) cin>>x[i];
		for(int i=1;i<=n;i++){
			f1[i]=lower_bound(x+1,x+n+1,x[i]-d)-x;
			f2[i]=upper_bound(x+1,x+n+1,x[i]+d)-x-1;
		}
		x[n+1]=x[n];
		mx=0;
		for(int i=n;i>=1;){
			int f=i;
			if(x[i]>=x[i+1]-d){
				while(f>=1&&x[f]>=x[i+1]-d) f--;
			}else{
				while(f>=1&&x[f]>=x[i]-d) f--;
			}
			mx++;
			fir[mx]=f+1,las[mx]=i;
			for(int j=fir[mx];j<=las[mx];j++) dp[j]=mx;
			i=f;
		}
		for(int i=1;i<=n;i++) g1[i].clear(),g2[i].clear();
		for(int i=1;i<=n;i++){
			g1[f1[i]].push_back(i);
			g2[f2[i]].push_back(i);
		}
		for(int i=n;i>=1;i--){
			d1[i]=c1[i]=h[i]=0;
			for(int j:g1[i]){
				if(dp[i]!=dp[j]) c1[i]++,d1[i]+=(f2[i]==j?d1[j]+h[j]:0);
				else if(i!=j) h[i]++;
			}
			d1[i]+=c1[i];
		}
		for(int i=1;i<=n;i++){
			d2[i]=c2[i]=0;
			for(int j:g2[i]) if(dp[i]!=dp[j]) c2[i]++,d2[i]+=(f1[i]==j?d2[j]:0);
			d2[i]+=c2[i];
		}
		ans=0;
		for(int i=1;i<=mx;i++) solve(i);
		for(int i=1;i<n;i++) if(dp[i]==dp[i+1]){
			int a=0,b=0;
			for(int j:g1[i]) if(dp[i]!=dp[j]){
				a++;
				if(f2[i+1]==j) a+=d1[j]+h[j];
			}
			for(int j:g2[i+1]) if(dp[i+1]!=dp[j]){
				b++;
				if(f1[i]==j) b+=d2[j];
			}
			ans+=1ll*a*b;
		}
		cout<<ans<<endl;
	}
}
int c,t;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>c>>t;
	while(t--) tymxz::subt();
	return 0;
} 

```
:::


一定要想清楚再写，这个做法太难了。

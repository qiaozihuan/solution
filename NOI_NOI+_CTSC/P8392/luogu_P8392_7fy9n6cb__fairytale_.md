主要讲一下证明。

首先全拿走，设拿走物品的总重量为 $S$。若 $S>l$ 则不断放回重量最大的；若 $S\le l-m$ 则不断放回重量最小的，最终一定会使 $S$ 落在 $(l-m,l]$ 内，这是因为物品重量的绝对值 $\le m$。

接下来我们通过加入和放回一些物品把 $S$ 调到 $l$。可以通过“ $S>l$ 就减，$S<l$ 就加”的方式重排加入和放回的顺序把 $S$ 始终控制在 $(l-m,l+m)$ 内。

接下来我们证明同一个 $S$ 出现两次一定不优，如果出现两次，那么这两次之间所有加入放回的动作形成一个环，我们可以把这个环平移到最开始，于是只需证 $S$ 第一次落在 $(l-m,l]$ 的数值出现两次一定不优。考虑反证，如果更优，那么这个环中加入的物品比拿出的物品更多，而我们把 $S$ 调回 $l$ 的过程，使用的是拿出物品最少的办法。如果存在这样一个环，那么把 $S$ 调回 $l$ 的过程再接上这个环，拿出的物品会变得更少，矛盾。

因为 $(l-m,l+m)$ 中的每个 $S$ 最多出现一次，所以调整过程中每个物品最多加入/放回 $\mathcal m$ 次（假设是加入，那么只会分别在 $(l-m,l)$ 加入一次，反之亦然），每次对背包大小的影响最多为 $m$，因此背包大小是 $m^2$ 的，接下来跑多重背包即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define mid ((l+r)>>1)
#define rep(x,qwq,qaq) for(int x=(qwq);x<=(qaq);++x)
using namespace std;
template<class _T>
void ckmax(_T &x,_T y) {
	x=max(x,y);
}
int F[180100],*f=F+90050;
int m,L;
int A[800],*a=A+400;
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>m>>L;
	rep(i,-m,m)cin>>a[i];
	int S=0,num=0;
	rep(i,-m,m)S+=a[i]*i,num+=a[i];
	vector<pii>V;
	auto add=[&](int w,int num,int op)->void {
		if(num==0)return;
		for(int i=1;i<=num;i<<=1)V.push_back({w*i,op*i}),num-=i;
		if(num)V.push_back({w*num,op*num});
	};
	{
		int d=(S>L?1:-1);
		for(int i=m*d; i!=0; i-=d) {
			int l=0,r=a[i],res=a[i];
			while(l<=r) {
				if(d==1?S-mid*i<=L:S-mid*i>L-m)res=mid,r=mid-1;
				else l=mid+1;
			}
			S-=res*i,num-=res;
			add(i,res,1);
			add(-i,a[i]-res,-1);
		}
		for(int i=-m*d; i!=0; i+=d)add(-i,a[i],-1);
		if(S<=L-m||S>L)return cout<<"impossible\n",0;
	}
	memset(F,-0x3f,sizeof F);
	f[S-L]=num;
	for(pii t:V) {
		int d=(t.fi<0?-1:1);
		for(int i=m*m*d;i!=-m*m*d&&abs(i-t.fi)<=m*m;i-=d)ckmax(f[i],f[i-t.fi]+t.se);
	}
	if(f[0]>=0)cout<<f[0]<<'\n';
	else cout<<"impossible\n";
	return 0;
}
```

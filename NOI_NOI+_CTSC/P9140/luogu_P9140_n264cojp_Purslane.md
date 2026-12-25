# Solution

你信不信我的同余最短路写的都是 Dijkstra /cf 学到了学到了。

$V$ 非常非常大，那么一看就不是纯 DP 做法。考虑要求总体积**恰好**是 $V$，因此我们可以借鉴刚入门时候的“分数背包”的做法，选取性价比最高的物品。假设这个物品的体积是 $v_0$，价值是 $c_0$。

那么考虑画一个圈，上面标有数字 $0$ 到 $v_0-1$。那么再模 $v_0$ 意义下，每个点 $i$ 向 $i+v_i$ 连价值为 $c_i$ 的边。然后跑最长路。

诶等等，好像我们没有用上性价比最高的背包。那么我们知道 $V \bmod v_0$ 的值之后，我们只知道用其他不是性价比最高的物品拼出 $kv_0+V \bmod v_0$ 的容量的最大价值，但是并不知道 $k$ 是多少啊！这样你就无法计算还能放多少个性价比最高的物品。

那么考虑最开始你一共能放 $\lfloor \frac{V}{v_0} \rfloor$ 个。 $k$ 每增加 $1$，你就得少放一个。因此你可以把一条边的边权减掉 $c_0$ 乘上他覆盖 $v_0-1$ 到 $0$ 这条边的次数。

然后使用其他题解提到的“转圈”法即可。

但是我们如何保证最终 $k$ 一定不会大于 $\lfloor \frac{V}{v_0} \rfloor$ 呢？事实上，最优情况下，我们一定不会重复经过同一个点，否则一定可以把这一段换成性价比最高的。因此最优情况下其他非性价比最高的物品最多小号 $10^{10}$ 个容量，不到 $V$。（也就是经典的错解不优思想）

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,q,pos,tot,v[MAXN],c[MAXN],dp[MAXN];
int calc(int st,int len,int tot) {
	if(tot-st>len) return 0;
	return (len-(tot-st))/tot+1;	
}
void update(int v,int C) {
	int l=__gcd(tot,v);
	ffor(i,0,l-1) {
		int tmp=i;
		while(1) {
			int nxt=(tmp+v)%tot;
			dp[nxt]=max(dp[nxt],dp[tmp]+C-calc(tmp,v,tot)*c[pos]),tmp=nxt;
			if(tmp==i) break;
		}
		while(1) {
			int nxt=(tmp+v)%tot;
			dp[nxt]=max(dp[nxt],dp[tmp]+C-calc(tmp,v,tot)*c[pos]),tmp=nxt;
			if(tmp==i) break;
		}
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>v[i]>>c[i];
	ffor(i,1,n) if(c[i]*v[pos]>=c[pos]*v[i]) pos=i;
	memset(dp,-0x3f,sizeof(dp));
	dp[0]=0,tot=v[pos];
	ffor(i,1,n) if(i!=pos) update(v[i],c[i]);
	ffor(i,1,q) {
		int v; cin>>v;
		if(dp[v%tot]+c[pos]*((v-v%tot)/tot)<=0) cout<<-1<<'\n';
		else cout<<dp[v%tot]+c[pos]*((v-v%tot)/tot)<<'\n';
	}
	return 0;
}
```

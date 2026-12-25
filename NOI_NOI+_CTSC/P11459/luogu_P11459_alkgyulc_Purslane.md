# Solution

设 $v_i$ 表示，变出一个以 $i$ 开头的 $\rm MOO$ 需要的代价。

则我们需要选出 $1 \le p_1 < p_2 < \cdots < p_k$，满足 $\forall 1 \le i < k$ 都有 $p_{i+1} - p_i \ge L$，并且 $\text{minimize} \sum_{i=1}^k v_{p_i}$。

先考虑 $L=1$，这个太简单了，直接使用小根一个堆，每次**选出转化代价最小的点**即可。

而我们声称答案具有凸性。

证明（来自官网，感觉很有意思）：

设选 $i$ 个点需要的最小代价是 $f_i$，我们想证明凸性，即 $f_{i-1} + f_{i+1} \ge 2 f_i$。

对于这种问题的证明，**我们可以将其转化为：给定 $k=i-1$ 和 $k=i+1$ 的解，就一定对 $k=i$ 构造一组解，其代价小于等于 $\dfrac{f_{i-1}+f_{i+1}}{2}$**。

假设你已经知道 $i-1$ 和 $i+1$ 的构造。**将两种构造的 $2i$ 条线段当成点，重叠的线段连边，会得到一个二分图，如下图所示**

![](https://s21.ax1x.com/2024/12/25/pAvF5yF.png)

重要性质：

1. 所有连通块**都是一条链**，分为四种情况：两个完全相同的线段的配对；减少连通块（最左边的情形）；不变连通块（中间的情形）；增加连通块（最右边的情形）。
2. 当 $i-1$ 的构造固定时，我们**可以调整 $i+1$ 的构造使得这三种连通块不会太多**。具体而言，对于不变连通块，**显然两侧的连通块的代价是一样的，否则可以调整**，而此时又可以将两侧调整成完全对齐；如果有减少连通块，一定有增加连通块，那这两个连通块两侧的代价和还是一样的，那么也可以用类似的手段调整为完全对齐。因此我们可以选择一个 $i+1$ 的构造，使得只有两个增加连通块。
3. 在上述的所有调整中，并不会产生新的边。因为我们可以对每个连通块想象一个左右边界，每次调整边界只会缩小不会增多，因此不会新增边，也不可能产生矛盾。

因此，$f_{i+1}-f_{i-1}=\Delta_1 + \Delta_2$，这两个 $\Delta$ 是上升链的增量。我们调整使得权值增加 $\min\{\Delta_1,\Delta_2\}$ 即可达成目的。

回到本题，我们知道了凸性，可以考虑分治。设 $s_{l,r,\ge 0/\ge 1/\ge 2,\ge 0/\ge 1/\ge 2}$ 表示的是区间 $[l,r]$ 中，选择了若干个点，最左、右端的点离左右端点的距离为 $0/1/\ge 2$，所需要的最小代价。

这个东西是凸的，因此可以使用**闵可夫斯基和进行合并**，复杂度为 $O(n \log n L^2)$。（注意长度为 $len$ 的区间中只有 $\lfloor \dfrac{len}{L} \rfloor$ 个元素）

可能有一些 Corner Case，所以我选择对长度 $\le 6$ 的区间进行暴力。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10,INF=1e16;
int n,L,c[MAXN],v[MAXN];
vector<int> operator +(vector<int> a,vector<int> b) {
	vector<int> ans;
	int p1=0,p2=0;
	while(p1<a.size()&&p2<b.size()) {
		ans.push_back(a[p1]+b[p2]);
		if(p1+1<a.size()&&p2+1<b.size()) {
			if(a[p1+1]-a[p1]<b[p2+1]-b[p2]) p1++;
			else p2++;	
		}
		else if(p1+1<a.size()) p1++;
		else p2++;
	}
	return ans;
}
vector<int> get_min(vector<int> a,vector<int> b) {
	while(a.size()<b.size()) a.push_back(INF);
	ffor(i,0,(int)b.size()-1) a[i]=min(a[i],b[i]);
	return a;
}
struct INFO {vector<int> vc[3][3];};
int dp[6][6];
INFO solve(int l,int r) {
	if(r-l+1<=5) {
		INFO res;
		ffor(d1,0,L-1) ffor(d2,0,L-1) {
			memset(dp,0x3f,sizeof(dp));
			ffor(i,l,r) if(i-l>=d1&&r-i>=d2) {
				dp[i-l+1][1]=v[i];
				ffor(j,2,i-l+1) if(i-l+1-L>=0) dp[i-l+1][j]=min(dp[i-l+1][j],dp[i-l+1-L][j-1]+v[i]);
				ffor(j,1,i-l+1) dp[i-l+1][j]=min(dp[i-l+1][j],dp[i-l][j]);
			}
			vector<int> ans;
			ans.push_back(0);
			ffor(j,1,r-l+1) {
				int mn=INF;
				ffor(p,l,r) mn=min(mn,dp[p-l+1][j]);
				if(mn<=1e10) ans.push_back(mn);
				else break ;	
			}
			res.vc[d1][d2]=ans;
		}
		return res;
	}
	int mid=(l+r>>1);
	INFO li=solve(l,mid),ri=solve(mid+1,r);
	INFO res;
	ffor(d1,0,L-1) ffor(d2,0,L-1) ffor(j,0,L-1) res.vc[d1][d2]=get_min(res.vc[d1][d2],li.vc[d1][j]+ri.vc[L-1-j][d2]);
	return res;
}
string S;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>L>>n>>S,S="&"+S;
	ffor(i,1,n) cin>>c[i];
	ffor(i,1,n-L+1) {
		if(S[i]=='O') v[i]+=c[i];
		ffor(j,i+1,i+L-1) if(S[j]=='M') v[i]+=c[j];	
	}
	auto info=solve(1,n-L+1);
	ffor(i,0,L-1) ffor(j,0,L-1) info.vc[0][0]=get_min(info.vc[0][0],info.vc[i][j]);
	ffor(i,1,n/L) cout<<info.vc[0][0][i]<<'\n';
	return 0;
}
```

我们称一个点把区间选中，当且仅当存在包含关系。

把包含关系的大区间删除，这不影响答案。

不考虑计数怎么做？那么可以直接贪心。

不过这不好扩展。

考虑 DP，由于区间只相交不包含那么 $l_i,r_i$ 都是可以排序成单调递增的样子，同时对于一个定点，包含它的区间的编号也是一个区间。

考虑 $f_i$ 为前 $i$ 个区间全部选中的最少点数。

考虑让 $i$ 区间包含的点，可以包含所有与它有交的区间（注意：这一段区间编号也是一段区间），从而让一段编号区间的区间全部点都符合条件了。

从上述角度入手，可以写出：

$$f_i=1+\min_{j<i,r_j\ge l_i}f_{j-1}$$

考虑如何扩展到计数上。这其实很简单了。

考虑到 $f_i$ 不降。（这就意味着 $j$ 越小越好，这也是贪心的来源）。

![](https://cdn.luogu.com.cn/upload/image_hosting/mhqfrc4o.png)

如图 $f_{1(绿)}=1,f_{2(红)}=1,f_{3(粉)}=2，f_{4(黄)}=2$。

现在我们要计算 $f_{5(蓝)}$。

如图，一个点把红色区间到蓝色区间全部选中，是最优秀的解。

接着，我们发现如果只从浅红色开始选起，也不劣。

但是如果只选黄色和蓝色，那么从 $f_{3}$ 转移就劣完了。称这个劣完了的位置为 $k$。

那么可以只从 $j$ 选起到 $i$ 的方案数是 $f_{j-1}\times (r_j-r_{j-1})$ 特别地，满足条件最小的 $j$，是 $f_{j-1}\times(r_j-l_i+1)$（可以拿上面的红色作为一个样例）。

那么恭喜你有 $O(n^2)$ 了。

考虑到转移区间 $[j,mid)$ 的端点 $j,mid-1$ 在随 $i$ 的增大而不降，two-pointer，可以维护。

而贡献 $f_{j-1}\times(r_j-l_i+1)$ 只有一个，另一类贡献与 $i$ 无关可以前缀和优化。

至此，我们就用 $O(T+\sum n\log n)$ 的时间过掉了该题。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
const int mod=1e9+7;
int len,m,n;
struct Point{
	int l,r;
}v[1000005];
int sum[1000005],cnt[1000005],val[1000005];
void solve(){
	cin>>m>>n;
	for(int i=1;i<=n;i++)v[i].l=v[i].r=sum[i]=cnt[i]=val[i]=0;len=0;
	for(int i=1;i<=n;i++)cin>>v[i].l>>v[i].r;
	sort(v+1,v+n+1,[](Point x,Point y){return (x.l==y.l)? x.r<y.r:x.l>y.l;});
	int minn=0x3f3f3f3f;
	
	for(int i=1;i<=n;i++){
		if(v[i].r>=minn)continue;
		minn=v[i].r;
		v[++len]=v[i];
	}
	for(int i=1;2*i<=len;i++)swap(v[i],v[len-i+1]);
	sum[0]=1;int l=0,r=0;
	// for(int i=1;i<=n;i++){
	// 	cout<<v[i].l<<" "<<v[i].r<<"\n";
	// }
	val[0]=v[1].r;
	long long res=v[1].r;
	for(int i=1;i<=len;i++){
		while(l<i&&v[l].r<=v[i].l){res-=val[l];l++;}
		if(r<l)r=l-1,res=0;
		while(r<i&&cnt[r]==cnt[l-1]){r++;res+=val[r];}res-=val[r];
		r--;
		res=(res%mod+mod)%mod;
		cnt[i]=cnt[l-1]+1;
		sum[i]=1ll*(v[l].r-v[i].l)*sum[l-1]%mod;
		sum[i]=(res+sum[i])%mod;
		// cout<<l<<" "<<r<<" "<<res<<"\n";
		val[i]=1ll*(v[i+1].r-v[i].r)*sum[i]%mod;
	}
	cout<<cnt[len]<<" "<<sum[len]<<"\n";
}
signed main(){
	// freopen("detect.in","r",stdin);
	// freopen("detect.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--)solve();
	return 0;
}
```

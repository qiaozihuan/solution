模拟赛题，因为一个特别难绷的原因没做出来。

对于所有数出现次数的 lowbit 取 gcd，从而可以得知 $0$ 的个数，将每个数都除以它，之后的过程假设没有 $0$，最后再将答案补上这些 $0$ 即可。

$S$ 集合的元素个数是容易获得的，接下来思考如何获得这些元素的值。考虑 $E_i\ge 0$ 的部分分，发现此时 $E$ 中最小的正整数一定是存在于 $S$ 中的。然后我们考虑将其删除，对 $E$ 做一个退背包的过程，然后重复进行此操作，即可获得所有元素（**当时我想成了，只需要直接取最小的若干个就是答案了，但是这显然不对**）。

现在有 $E_i<0$ 的部分，考虑将其**转化为全是正数的情况**。具体来说，$E$ 中的最小值一定是所有负数的和，设为 $-V$，那么将这个题意写成生成函数的形式，我们有：

$$\prod (x^{a_i}+1)=B$$

如果能给所有 $a_i<0$ 的二项式乘上 $x^{-a_i}$，我们就能将其转成 $(x^{-a_i}+1)$ 这一正指数情况，然后我们发现**这就是两边同时乘 $x^V$**。

再套用上面的做法，可以得到 $S$ 中所有数的绝对值（设这个多重集为 $R$），但仍无法确定 $S$。考虑要求 $S$ 的最小字典序，我们就从大到小枚举 $R$ 中的元素，尝试让其取负，如果它取负的情况下存在一组解则合法。根据刚才的推导，判断是否存在一组解，事实上只需要使得取负的数的总和是 $-V$，也就是在对于从大到小顺序的一个后缀求可行性背包。虽然值域很大，但是不同的数只有 $O(P)$ 量级，所以可以使用 umap 存储。

于是做完，时间复杂度 $O(TP|S|)$。

:::success[代码]

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
#define pi pair<int,int>
using namespace std;
int n,t,k,lbx[N];
pi a[N],b[105];
unordered_map<int,int>vis[65],zun,fzj;
int ans[105],t2;
int T;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	for(int tt=1;tt<=T;++tt){
		for(int i=1;i<=60;++i)vis[i].clear();
		zun.clear();fzj.clear();
		t=t2=0;k=0;
		int g=0;
		cin>>n;
		for(int i=1;i<=n;++i)cin>>a[i].first;
		for(int i=1;i<=n;++i){
			cin>>a[i].second;
			g=__gcd(g,a[i].second&(-a[i].second));
		}
		for(int i=1;i<=n;++i)a[i].second/=g,k+=a[i].second;
		int z=__lg(g);
		k=__lg(k);
		if(k==0){
			cout<<"Case #"<<tt<<": ";
			for(int i=1;i<=z;++i)cout<<"0 ";cout<<'\n';
			continue;
		}
		sort(a+1,a+n+1);
		int V=-a[1].first;
		for(int i=1;i<=n;++i)lbx[i]=a[i].first+V,zun[a[i].first+V]=a[i].second;
		for(int i=1;i<=k;++i){
			int mn=1e18;
			for(auto it:zun){
				int x=it.first;
				if(x!=0&&it.second>0&&x<mn)mn=x;
			}
			fzj[mn]++;
			for(int j=1;j<=n;++j){
				int x=lbx[j];
				if(zun.count(x+mn))zun[x+mn]-=zun[x];
			}
		}
		for(auto it:fzj)b[++t]={it.first,it.second};
		sort(b+1,b+t+1);
		vis[0][0]=1;
		for(int i=1;i<=t;++i){
			for(int j=0;j<=b[i].second;++j){
				for(auto it:vis[i-1]){
					vis[i][it.first+b[i].first*j]|=vis[i-1][it.first];
				}
			}
		}
		int now=V;
		for(int i=t;i>=1;--i){
			for(int j=b[i].second;j>=0;--j){
				if(vis[i-1].count(now-b[i].first*j)){
					for(int k=1;k<=j;++k)ans[++t2]=-b[i].first;
					for(int k=1;k<=b[i].second-j;++k)ans[++t2]=b[i].first;
					now-=b[i].first*j;
					break;
				}
			}
		}
		for(int i=1;i<=z;++i)ans[++t2]=0;
		sort(ans+1,ans+t2+1);
		cout<<"Case #"<<tt<<": ";
		for(int i=1;i<=t2;++i)cout<<ans[i]<<" ";
		cout<<'\n';
	}
	return 0;
}
```

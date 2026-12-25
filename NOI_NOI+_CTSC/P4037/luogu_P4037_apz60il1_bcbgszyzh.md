全新升级！格式已经修复上期博客提出的问题。
通过教练和同学的帮助，历经十一个月的没思路，成功 AC 了这道紫题，开心，写篇题解纪念下。
## 思路

先假设没有高级装备：我们就可以令 $dp_x$ 表示枚举到 $i$，容量是 $x$ 的最优答案。于是就可以非常简单的推导的 dp 公式，这里不再赘述。再回到原题。我们可以发现，整个兑换升级的过程所给出的参数，相当于一个森林。于是我们考虑进行 $3$ 层嵌套的树上 DP，状态其实和背包的定义差不多，我们定义 $dp_{i,j,k}$ 表示现在我们考虑 $i$ 号节点，预留 $i$ 号节点的装备 $j$ 个，已经花了 $k$ 元所能获得的最多力量值。题目的背包是一个分组背包，然后可以很符合逻辑地嵌套 DP：枚举每一个叶子节点，这里每一个叶子都是一组物品。在这里又是一个分组背包。具体我会附上代码供各位参考。

## 代码
```cpp line-numbers
//忽如一夜春风来，千树万树梨花开。
#include<bits/stdc++.h>
using namespace std;
#define int long long
typedef pair<int,int> pii;
int n,m;
int a[66],b[66],d[66],cnt[66],fa[66],f[66][132][35*66],g[35*66];
int ans=0;
char c;
vector<pii>e[66];
void dfs(int x){
	for(pii i:e[x]){
		int xx=i.first,yy=i.second;
		dfs(xx);
		cnt[x]=min(cnt[xx]/yy,cnt[x]);
		b[x]+=b[xx]*yy;
	}
	cnt[x]=min(cnt[x],m/b[x]);
	for(int i=0;i<=cnt[x];++i){
		int nw=i*b[x];
		memset(g,0,sizeof g);
		for(pii I:e[x]){
			int xx=I.first,yy=i*I.second;
			for(int k=m;k>=0;--k){
				for(int L=0;L<=k;++L){
					g[k]=max(g[k],g[k-L]+f[xx][yy][L]);
				}
			}
		}
		for(int j=0;j<=i;++j){
			for(int k=m;k>=nw;--k){
				f[x][j][k-j*b[x]]=max(f[x][j][k-j*b[x]],g[k-nw]+a[x]*(i-j));
				ans=max(ans,f[x][j][k]);
			}
		}
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		cin>>a[i]>>c;
		if(c=='A'){
			cin>>d[i];
			cnt[i]=INT_MAX;
			for(int j=1;j<=d[i];++j){
				int id,num;
				cin>>id>>num;
				e[i].push_back(make_pair(id,num));
				fa[id]=i;
			}
		}else{
			cin>>b[i]>>cnt[i];
		}
	}
	for(int i=1;i<=n;++i){
		if(!fa[i])dfs(i);
	}
	cout<<ans;
 	return 0;
}
```

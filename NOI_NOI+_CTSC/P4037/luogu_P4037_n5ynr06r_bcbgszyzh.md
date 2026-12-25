通过教练和同学的帮助，历经十一个月的没思路，成功 AC 了这道紫题，开心，写篇题解纪念下。
## 思路
这是一道非常毒瘤的题目，还让我想起了@[流水行船CCD](https://www.luogu.com.cn/user/377153)发的[这个](https://cdn.luogu.com.cn/upload/image_hosting/r411eojy.png)图片。

一月十八号，某机房大佬推荐我这道题，我第一眼看这道题目是一个贪心，可是被我证伪了。于是我抛弃了这道题整整十一个月，到昨天，想到了可以使用树上背包解决问题。

先假设没有高级装备：

我们可以参考一下背包 dp 的状态定义：

$dp_x$ 表示枚举到 $i$，容量是 $x$ 的最优答案。

于是就可以推导的 dp 公式，这里不再赘述。

再回到原题：

我们可以发现，整个兑换升级的过程所给出的参数，相当于一个森林。于是我们考虑进行 $3$ 层嵌套的树上 DP，状态其实和背包的定义差不多，我们定义 $dp_{i,j,k}$ 表示现在我们考虑 $i$ 号节点，预留 $i$ 号装备 $j$ 个，已经花了 $k$ 元所能获得的最多力量值。

题目的背包是一个分组背包，然后可以很符合逻辑地嵌套 DP：枚举每一个叶子节点，这里每一个叶子都是一组物品。在这里又是一个分组背包。具体我会附上代码供各位参考。


## 代码
今天完成的代码，热乎的，如果有可以优化到时间限制的三分之一的可以私信我给我版本，因为有人问我可不可以给一个优化到时间限制的三分之一的版本。
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=60,inf=2147000000;//定义MAXN(具体数值看数据范围),inf接近int的极限
int n,m,a[MAXN],b[MAXN],d[MAXN],cnt[MAXN],fa[MAXN],f[MAXN][2*MAXN][35*MAXN],g[35*MAXN],ans;//定义一大堆变量
char c;
vector<pair<int,int>>e[MAXN];
void dfs(int now){
	for(auto p:e[now]){
		int X=p.first,Y=p.second;//防止变量名重复，我们使用大写字母
		dfs(X);
		cnt[now]=min(cnt[X]/Y,cnt[now]);
		b[now]+=b[X]*Y;
	}
	cnt[now]=min(cnt[now],m/b[now]);
	for(int i=0;i<=cnt[now];++i){
		int Now=i*b[now];
		memset(g,0,sizeof g);
		for(auto it:e[now]){
			int X=it.first,Y=i*it.second;
			for(int k=m;k>=0;--k){
				for(int K=0;K<=k;++K){
					g[k]=max(g[k],g[k-K]+f[X][Y][K]);
				}
			}
		}
		for(int j=0;j<=i;++j){
			for(int k=m;k>=Now;--k){
				f[now][j][k-j*b[now]]=max(f[now][j][k-j*b[now]],g[k-Now]+a[now]*(i-j));
				ans=max(ans,f[now][j][k]);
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
			cnt[i]=inf;
			for(int j=1,num,id;j<=d[i];++j){
				cin>>id>>num;
				e[i].push_back(make_pair(id,num));
				fa[id]=i;
			}
		}else{
			cin>>b[i]>>cnt[i];
		}
	}
	for(int i=1;i<=n;++i){
		if(!fa[i]){
			dfs(i);
		}
	}
	printf("%d",ans);
	return 0;
}
//对了，最近新上映的电影去看了吗（据说挺好看的），我反正没去，备赛 OI。
```
## 后记
本蒟蒻第一篇紫题题解（虽然从没写过蓝题题解，以后我也会写第一篇蓝题题解），请各位多多资瓷，多多点赞，多多关注我的账号，谢谢。

### [P9527 洒水器](https://www.luogu.com.cn/problem/P9527)

~~疑似有点太人类智慧导致好长时间学不懂 / ll。~~

不能暴力做，发现 $d\le 40$，考虑在祖先上打标记。$tag_{u,i}$ 表示在 $u$ 的子树中和 $u$ 的距离 $\le i$ 的 $v$ 的 $tag$。查询时暴力找 $d$ 级祖先即可。

此时修改和查询均是 $O(d)$ 的。

此时有一些点会被多次标记，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/oa2dcvap.png)

$u$ 是当前点，$anc$ 是 $u$ 的一个祖先，$u$ 在 $anc$ 的儿子 $son$ 的子树中。当 $tag_{son,d-dis(son,u)},tag_{anc,d-dis(anc,u)}$ 分别覆盖（蓝色和黄色三角形）一次时，中间的绿色三角形那一块明显被多覆盖了一次。而这块三角形表示出来就是 $tag_{son,d-dis(anc,u)-1}$ 即 $tag_{son,d-dis(son,u)-2}$。那我们每次只要在形如这样的位置上除以 $w$ 就可以了。

问题是不保证模数有逆元。

观察到对于 $son$ 来说，只有两个更新：$tag_{son,d-dis(son,u)}\times w,tag_{son,d-dis(son,u)-2}\div w$。于是相当于 $tag_{son,d-dis(son,u)-2}$ 这一块没有操作，$son$ 的第 $d-dis(son,u),d-dis(son,u)-1$ 级后代 $\times w$。

于是更改 $tag_{u,i}$ 的定义为 $u$ 子树内距离 $u$ **恰好为 $i$** 的 $tag$。对于每个位置只用更新两个位置，所以修改还是 $O(d)$ 的。

非常优雅地做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=200004,maxd=42;
int n,mod,q;
inline void mult(int &x,int y){x=1ll*x*y%mod;}
struct Edge{int to,nxt;}edg[maxn<<1];
int hd[maxn],tt;
inline void add(int u,int v){edg[++tt]={v,hd[u]};hd[u]=tt;}
int h[maxn];
int f[maxn];
int tag[maxn][maxd];
inline void dfs(int u,int fa){
	f[u]=fa;for(int i=0;i<maxd;i++)tag[u][i]=1;//tag初值为1
	for(int e=hd[u],v;e;e=edg[e].nxt){v=edg[e].to;(v^fa)&&(dfs(v,u),1121);}
}
inline void upd(int u,int d,int w){
	while(d>=0){
		mult(tag[u][d],w);(d>=1)&&(mult(tag[u][d-1],w),528);//对于每个店更新两层后代
		if(u==1){for(int i=d-2;i>=0;i--)mult(tag[u][i],w);break;}//在根的位置要把祖先的贡献全部清掉
		u=f[u],d--;
	}
}
inline int qry(int u){int ans=h[u];for(int d=0;u>=1&&d<maxd;d++,u=f[u])mult(ans,tag[u][d]);return ans;}//暴力跳祖先统计答案
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>mod;
	for(int i=1,u,v;i<n;i++){cin>>u>>v;add(u,v);add(v,u);}
	for(int i=1;i<=n;i++)cin>>h[i];dfs(1,0);
	cin>>q;
	for(int i=1,op,x,r,w;i<=q;i++){
		cin>>op>>x;
		if(op==1){cin>>r>>w;upd(x,r,w);}
		else{cout<<qry(x)<<'\n';}
	} 
	return 0;
}
```

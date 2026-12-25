[题目](https://www.luogu.com.cn/problem/P17708)

## 0x01 思路

这是二分图最大权匹配。

我们先从所求期望入手。假设已经选好了 Bob 的一支队伍，总实力为 $b_i + c_j$，如果它与 Amy 的一支队伍 $a_k$ 所对应，且 $b_i + c_j > a_k$，则 Bob 可以获得 $p_k$ 的声誉数。随机情况共有 $n!$ 种，已有一对匹配，则目前的这种匹配情况共有 $(n-1)!$ 种，也就是说，针对目前的匹配，出现的概率为 $\frac{(n-1)!}{n!} = \frac{1}{n}$，对所有匹配分析后，该匹配对总期望的贡献就是 $\frac{1}{n} \sum_{b_i + c_j > a_k} p_k$，题目要求最后乘 $n$，就没有 $\frac{1}{n}$ 这个系数了。

所以我们对 $i$ 和 $j$ 连一条边，权值为 $\sum_{b_i + c_j > a_k} p_k$，之后跑二分图最大权匹配，总和就是题目所求。

建边时需要 $O(n^2)$ 枚举两个端点，$O(n)$ 去计算边权（其实可以排序后 $O(\log n)$ 求，赛时没打）。再用 $O(n^3)$ 跑一遍就行了，空间复杂度 $O(n^2)$。

## 0x02 代码

:::info[赛时代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define debug cout<<"---Successfully---\n"
#define fup(a,b,c) for(int a=(b);a<=(c);a++)
#define int long long
#define endl '\n'
#define ssj 0
const int N=510;
/*---------- Paste Clipboard ----------*/
#if defined(WLSSJ)&&defined(_WIN32)
#include<io.h>
struct _Clip{
	FILE*f=_popen("powershell -NoP -c Get-Clipboard 2>nul","r");
	_Clip(){if(f)_dup2(_fileno(f),0);}
	~_Clip(){if(f)_pclose(f);}
}_clip;
#endif
int n,ans;
int b[N],c[N];
int edge[N][N];
struct node{
	int k,v;
}a[N];
int lx[N],ly[N],slack[N],px[N],py[N],pre[N];
bool vx[N],vy[N];
queue<int > q;
void aug(int v){
	int t=0;
	while(v){t=px[pre[v]];px[pre[v]]=v;py[v]=pre[v];v=t;}
}
void bfs(int s){
	for(int i=1;i<=n;i++) vx[i]=vy[i]=0,slack[i]=2e18;
	while(!q.empty()) q.pop();q.push(s);
	while(true){
		while(!q.empty()){
			int u=q.front();q.pop();vx[u]=1;
			for(int v=1;v<=n;v++){
				if(!vy[v]){
					if(lx[u]+ly[v]-edge[u][v]<slack[v]){
						slack[v]=lx[u]+ly[v]-edge[u][v];
						pre[v]=u;
						if(!slack[v]){
							vy[v]=1;
							if(!py[v]){aug(v);return;}
							else q.push(py[v]);
						}
					}
				}
			}
		}
		int d=2e18;
		for(int u=1;u<=n;u++) if(!vy[u]) d=min(d,slack[u]);
		for(int u=1;u<=n;u++){
			if(vx[u]) lx[u]-=d;
			if(vy[u]) ly[u]+=d;
			else slack[u]-=d;
		}
		for(int u=1;u<=n;u++){
			if(!vy[u]&&!slack[u]){
				vy[u]=1;
				if(!py[u]){aug(u);return;}
				else q.push(py[u]);
			}
		}
	}
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].k;
	for(int i=1;i<=n;i++) cin>>a[i].v;
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<=n;i++) cin>>c[i];
	sort(a+1,a+1+n,[&](node a,node b){return a.k<b.k;});
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			int val=b[i]+c[j];
			for(int k=1;k<=n&&a[k].k<val;k++) edge[i][j]+=a[k].v;
		}
	}
	for(int i=1;i<=n;i++){
		lx[i]=-2e18;ly[i]=0;
		for(int j=1;j<=n;j++) lx[i]=max(lx[i],edge[i][j]);
	}
	for(int i=1;i<=n;i++) bfs(i);
	for(int i=1;i<=n;i++) ans+=lx[i]+ly[i];
	cout<<ans<<endl;
	return ssj;
}
```
:::

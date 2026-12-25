## 题目描述
定义无向图 $G$ 的最小割为：一个去掉后可以使 $G$ 变成两个连通分量，且边权和最小的边集的边权和。

给出一张无向图 $G$，求其最小割。
## 这就是简单的图论知识（Stoer–Wagner 算法）
对于任何被激活的点 $v$，$w(A_v, v) \le w(C_v)$。

证明：使用数学归纳法。

对于第一个被激活的点 $v_0$，由定义可知 $w(A_{v_0}, v_0) = w(C_{v_0})$。

对于之后两个被激活的点 $u$, $v$，假设 $\operatorname{pos}(v) < \operatorname{pos}(u)$，则有：

$w(A_u, u) = w(A_v, u) + w(A_u - A_v, u)$

又，已知：

$w(A_v, u) \le w(A_v, v)$ 并且 $w(A_v, v) \le w(C_v)$ 联立可得：

$w(A_u, u) \le w(C_v) + w(A_u - A_v, u)$

由于 $w(A_u - A_v, u)$ 对 $w(C_u)$有贡献而对 $w(C_v)$ 没有贡献，在所有边均为正权的情况下，可导出：

$w(A_u,u) \le w(C_u)$

由归纳法得证。

由于 $\operatorname{pos}(s) < \operatorname{pos}(t)$，并且 $s$, $t$ 不在同一连通块，因此 $t$ 会被激活，由此可以得出 $w(A_t, t) \le w(C_t) = w(C)$。
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline","-fgcse","-fgcse-lm","-fipa-sra","-ftree-pre","-ftree-vrp","-fpeephole2","-ffast-math","-fsched-spec","unroll-loops","-falign-jumps","-falign-loops","-falign-labels","-fdevirtualize","-fcaller-saves","-fcrossjumping","-fthread-jumps","-funroll-loops","-fwhole-program","-freorder-blocks","-fschedule-insns","inline-functions","-ftree-tail-merge","-fschedule-insns2","-fstrict-aliasing","-fstrict-overflow","-falign-functions","-fcse-skip-blocks","-fcse-follow-jumps","-fsched-interblock","-fpartial-inlining","no-stack-protector","-freorder-functions","-findirect-inlining","-fhoist-adjacent-loads","-frerun-cse-after-loop","inline-small-functions","-finline-small-functions","-ftree-switch-conversion","-foptimize-sibling-calls","-fexpensive-optimizations","-funsafe-loop-optimizations","inline-functions-called-once","-fdelete-null-pointer-checks")
//#pragma G++ optimize(1,2,3,"Ofast","inline","-fgcse","-fgcse-lm","-fipa-sra","-ftree-pre","-ftree-vrp","-fpeephole2","-ffast-math","-fsched-spec","unroll-loops","-falign-jumps","-falign-loops","-falign-labels","-fdevirtualize","-fcaller-saves","-fcrossjumping","-fthread-jumps","-funroll-loops","-fwhole-program","-freorder-blocks","-fschedule-insns","inline-functions","-ftree-tail-merge","-fschedule-insns2","-fstrict-aliasing","-fstrict-overflow","-falign-functions","-fcse-skip-blocks","-fcse-follow-jumps","-fsched-interblock","-fpartial-inlining","no-stack-protector","-freorder-functions","-findirect-inlining","-fhoist-adjacent-loads","-frerun-cse-after-loop","inline-small-functions","-finline-small-functions","-ftree-switch-conversion","-foptimize-sibling-calls","-fexpensive-optimizations","-funsafe-loop-optimizations","inline-functions-called-once","-fdelete-null-pointer-checks")       //O3优化
#define int long long
using namespace std;
const int N=601;
const int inf=0x3f3f3f3f;
int fa[N],siz[N],edge[N][N],dist[N],vis[N],bin[N],n, m;//定义
int find(int x){  查找（并查集模板）
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
int contract(int &s, int &t){
	memset(dist,0,sizeof(dist));
	memset(vis,false,sizeof(vis));
	int k,mincut,maxc;
	for(int i=1;i<=n;i++){
		k=-1;
		maxc=-1;
		for(int j=1;j<=n;j++) if(!bin[j]&&!vis[j]&&dist[j]>maxc) k=j,maxc=dist[j];
		if(k==-1) return mincut;
		s=t,t=k;
		mincut=maxc;
		vis[k]=true;
		for(int j=1;j<=n;j++) if(!bin[j]&&!vis[j]) dist[j]+=edge[k][j];
	}
	return mincut;
}

int Stoer_Wagner(){  二分
	int mincut,s,t,ans;
	for(int i=1;i<n;i++){
		mincut=inf;
		ans=contract(s,t);
		bin[t]=true;
		if(mincut>ans) mincut=ans;
		if(mincut==0) return 0;
		for(int j=1;j<=n;j++) if(!bin[j]) edge[s][j]=(edge[j][s]+=edge[j][t]);
	}
	return mincut;
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0); //优化cin和cout
	cin>>n>>m;
	if(m<n-1){  //特判
		cout<<0;
		return 0;
	}
	for(int i=1;i<=n;i++) fa[i]=i,siz[i]=1; //初始化
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		int fu=find(u),fv=find(v);  
		if(fu!=fv){      //并查集模板
			if(siz[fu]>siz[fv]) swap(fu,fv);
			fa[fu]=fv,siz[fv]+=siz[fu];
		}
		edge[u][v]+=w,edge[v][u]+=w;
	}
	int fr=find(1);
	if(siz[fr]!=n){    \\特判
		cout<<0;
		return 0;
	}
	cout<<Stoer_Wagner();  \\最后输出
}
```

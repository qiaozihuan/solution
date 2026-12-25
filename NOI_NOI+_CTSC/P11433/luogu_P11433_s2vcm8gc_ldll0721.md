三级甲：瞎搞的不是正解（应该）（未证明正确性），建议还是去看正解。

首先考虑最暴力的想法：一个点一个的都去搜，搜到一个三元完全图就把这三个点删掉。但是会出现这样一种情况，就是删去的这个图影响了其他多个完全图，导致后续无法找出一个完整的三元完全图。

所以我们可以给先预处理出每个点的度数，排序一下再从度数小的点开始搜，并且在搜索图时进行一个判断，选择这个点所有图中度数之和最小的一个图，并把他们删去，这样尽可能的避免了影响图数过多。

但是如果这样写就会发生一个问题，可以发现，本题的数据范围 $1\le n,\sum n\le 300$，但是边的数量 $0\le m\le 10^6$,可得图中边的数量远远大于正常可出现边的数量。**所以必然会出现重边，而一个完全图是针对点来进行选的，而这些多余的边会严重影响我们的时间复杂度和度数大小的影响。**

**于是我们就可以通过在建边时通过去重边的方式来将边的最大值压缩至 $9\times10^4$。并且判断度数时不会因为重边影响方案，这样我们的正确性和运行时间就会极大地降低。**

然后这道紫题就这样被糊过去了（雾）。

**code：**

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define maxn 2000005
int n, m, ms[maxn], cnt, h[maxn << 1], vis[maxn], tj, T,fir,sec,thi,minn,dt[maxn],mp[3005][3005];
struct node {
	int next, to;
} e[maxn << 2];
struct ans {
	int a, b, c;
} ed[maxn << 1];
struct val{
	int qz,id;
}du[maxn];
bool cmp(val x,val y){
	return x.qz<y.qz;
}
void add(int u, int v) {
	e[++cnt].to = v;
	e[cnt].next = h[u];
	h[u] = cnt;
}
void dfs(int u, int step, int fs, int se, int th) {
	if (step == 4) {
		if (u == fs) {
//			if (vis[fs] == 1 || vis[se] == 1 || vis[th] == 1)return;
//			ed[++tj] = {fs, se, th};
//			vis[fs] = vis[se] = vis[th] = 1;
            if(dt[fs]+dt[se]+dt[th]<minn){
				minn=dt[fs]+dt[se]+dt[th];
				fir=fs;sec=se;thi=th;
			}
		}
		return;
	}
	for (int i = h[u]; i; i = e[i].next) {
		int v = e[i].to;
		if ((v == fs || v == se) && (step != 3))continue;
		if (step == 1)dfs(v, step + 1, fs, v, th);
		if (step == 2)dfs(v, step + 1, fs, se, v);
		if(step==3)dfs(v,step+1,fs,se,th);
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> T;
	while (T--) {
		memset(ed,0,sizeof(ed));
		cnt=0;tj=0;
		//memset(h,0,sizeof(h));
		//memset(vis,0,sizeof(vis));
		memset(e,0,sizeof(e));
		memset(du,0,sizeof(du));
		memset(mp,0,sizeof(mp));
		for(int i=0;i<=2000000;i++){
			vis[i]=0;
			h[i]=0;dt[i]=0;
		}
		cin >> n >> m;
		for (int i = 1; i <= m; i++) {
			int u, v;
			cin >> u >> v;
			if(mp[u][v]==1)continue;
			mp[u][v]=1;
			mp[v][u]=1;
			add(u, v);
			add(v, u);
			du[u].qz++;
			du[v].qz++;
			du[u].id=u;
			du[v].id=v;
		}
		sort(du+1,du+6*n+1,cmp);
		for(int i=1;i<=6*n;i++){
			dt[du[i].id]=du[i].qz;
		}
		for (int i = 1; i <= 6 * n; i++) {
			int id=du[i].id;
			fir=0,sec=0,thi=0,minn=2147483647;
			if(vis[id]!=1){
				dfs(id, 1, id, 0, 0);
				ed[++tj]={fir,sec,thi};
				vis[fir]=1;vis[sec]=1;vis[thi]=1;
			}
		}
		for (int i = 1; i <= n; i++) {
			cout << ed[i].a << " " << ed[i].b << " " << ed[i].c << endl;
		}
	}
	return 0;
}

```

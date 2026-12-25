## 思路
发现题目有两部分组成。一个是最小生成树的约束，一个是给出一个方案满足条件。

先考虑最小生成树。

---
建议画图理解。   
考虑一条非树边 $i$，连接 $u,v$，权值为 $w$。   
我们发现它不是非树边权值就必须要 $u\to v$ 在最小生成树上的路径的每一条边的权值都要大。   
不然我们就可以将某一条大于等于 $w$ 替换为该边，那么就成为了非树边，此时的生成树是不劣于刚才的最小生成树的。  

考虑具体约束，发现路径上的树边的权值都会**小于** $r_i$，不然无论非树边的权值多么大都会被替换。   
而非树边的权值都要大于树边的 $l_j$，不然无论树边多么小都会被替代。   
于是这一对可以用树上倍增状物来做。  
查询是简单的，修改的话可以按照跳的步数倒序往下传递，跟懒标记相似。

---
考虑如何生成方案。   
那么题目就转化为了：
> 给出 $l_i,r_i$，求一个 $1$ 到 $m$ 的排列 $a$ 使得 $l_i\le a_i\le r_i$。

不难贪一下。   
考虑将这些限制按 $l_i$ 排序，遍历到 $i$，遍历所有没进过遍历过的 $l_j\le i$ 的 $j$，用一个小根堆存储它们的 $r_i$，对于当前的小根堆，如果弹出的 $r_i\lt i$ 则不合法，否则将 $i$ 填到那个位置上。  

如果不是按小根堆取显然不优，如果不按左端点排序也是显然不优的。

然后代码很一坨，如果你被卡了注意到邻接表遍历其实也是比较慢的所以建议存一下 DFS 序。   
当然也有可能只是 $t\le 10^5$ 的问题。
```cpp
#include <bits/stdc++.h>
#define SACRIFICING using
#define THE namespace
#define ROOK std
SACRIFICING THE ROOK;
typedef long long ll;
int n,m;
struct node{
	int u,v,l,r;
}e[500009];
struct nodessss{
	vector<node>s;
}a[500009];
vector<int>ord;
int dep[500009],st[29][500009],minn[29][500009],maxn[29][500009];
int l[500009],r[500009];
void dfs(int x,int fa,node ed){
	dep[x]=dep[fa]+1;
	st[0][x]=fa;
	for(int i=1;i<=20;i++){
		st[i][x]=st[i-1][st[i-1][x]];
		maxn[i][x]=max(maxn[i-1][x],maxn[i-1][st[i-1][x]]);
	}
	ord.push_back(x);
  //  cout<<x<<' '<<fa<<'\n';
	for(node i:a[x].s){
		if(i.v==fa)continue;
		maxn[0][i.v]=i.l;
		dfs(i.v,x,i);
	}
}
int cg(int x,int y,int s){
	if(dep[x]>dep[y])swap(x,y);
	int maxns=0;
	for(int i=20;i>=0;i--){
		if(dep[st[i][y]]>=dep[x]){
			maxns=max(maxns,maxn[i][y]);
			minn[i][y]=min(minn[i][y],s);
			y=st[i][y];
		}
	}
	if(x==y)return maxns;
	for(int i=20;i>=0;i--){
		if(st[i][x]!=st[i][y]){
			maxns=max({maxns,maxn[i][y],maxn[i][x]});
			minn[i][y]=min(minn[i][y],s);
			minn[i][x]=min(minn[i][x],s);
			y=st[i][y];
			x=st[i][x];
		}
	}
	minn[0][x]=min(minn[0][x],s);
	minn[0][y]=min(minn[0][y],s);
	maxns=max({maxns,maxn[0][x],maxn[0][y]});
	return maxns;
}
priority_queue<pair<int,int> >pq;
pair<int,int>b[500009];
int sd[500009];
void Main(){
	ord.clear();
    for(int i=1;i<=n;i++){
        a[i].s.clear();
    }
    
    while(!pq.empty())pq.pop();
    scanf("%d%d",&n,&m);
    for(int i=0;i<=20;i++){
        for(int j=1;j<=n;j++){
            minn[i][j]=2147483600;
            maxn[i][j]=st[i][j];
        }
    }
	for(int i=1,u,v,l,r;i<=m;i++){
        scanf("%d%d%d%d",&u,&v,&l,&r);
		e[i]={u,v,l,r};
		if(i<n){
			a[u].s.push_back(e[i]);
			a[v].s.push_back({v,u,l,r});
		}
	}
	dfs(1,0,{0,0,0,0});
	for(int i=1;i<=m;i++){
		l[i]=e[i].l;
		r[i]=e[i].r;
	}
	for(int i=n;i<=m;i++){
		l[i]=max(l[i],cg(e[i].u,e[i].v,r[i]-1)+1);
	}
	for(int j=19;j>=0;j--){
		for(int x:ord){
			minn[j][x]=min(minn[j][x],minn[j+1][x]);
			if(st[j][x]){
				minn[j][st[j][x]]=min(minn[j][st[j][x]],minn[j+1][x]);
			}
		}
	}
	for(int i=1;i<n;i++){
		r[i]=min(r[i],minn[0][((dep[e[i].u]>dep[e[i].v])?e[i].u:e[i].v)]);
	}
	for(int i=1;i<=m;i++){
		b[i]={l[i],i};
        //cout<<l[i]<<' '<<r[i]<<'\n';
	}
	sort(b+1,b+1+m);
	int cur=1;
	for(int i=1;i<=m;i++){
		while(cur<=m&&i>=b[cur].first){
			pq.push({-r[b[cur].second],b[cur].second});
			cur++;
		}
        //cout<<pq.top().first<<' '<<i<<'\n';
		if(pq.empty()||-pq.top().first<i){
			puts("No");
			return ;
		}
		pair<int,int>_=pq.top();
		pq.pop();
		sd[_.second]=i;
	}
	puts("Yes");
	for(int i=1;i<=m;i++){
        printf("%d ",sd[i]);
	}
	puts(""); 
}
int main(){
	int t;
    scanf("%d",&t);
	while(t--)Main();
	return 0;
}

```

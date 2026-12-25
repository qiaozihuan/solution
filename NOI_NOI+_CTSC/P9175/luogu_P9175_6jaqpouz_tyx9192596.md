## P9175 [COCI 2022/2023 #4] Mreža 题解

[题目链接](https://www.luogu.com.cn/problem/P9175)

### 思路：

每次询问要使最低驾驶速度最大，容易想到二分最低驾驶速度，`check()` 就是每次修改最低的 $v_i$，用 $e_i$ 欧元能不能使所有低于 $mid$ 的 $v_i$ 都被修改。显然 $a_i$ 到 $b_i$ 之间如果有 $s_i < mid$ 则不能满足条件。

所以想到用在树上建立可持久化权值线段树优化，把询问拆成 $u$ 到 $lca$ 加上 $v$ 到 $lca$，初始化从 $root_{fa_i}$ 转移到 $root_{i}$，每次询问在权值线段树上二分求出最小的权值使 $sum_u - sum_{lca} + sum_v - sum_{lca}$ **大于** $e_i$，再与链上 $s_i$ 的最小值取最小即可。时间复杂度 $O((n+m) \log V + m \log n)$。

AC 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,X,Y,V,C,S,r[100005],fa[17][100005],st[17][100005];
pair<int,int> tlca;
int de[100005];
int cnt,bcnt,h[100005],rt[100005];
long long ew;
struct lyt{
	int prv,to,ki,w,kp;
}p[200005];
void addb(int u,int v,int ki,int w,int kp){
	p[++bcnt].prv=h[u];
	p[bcnt].to=v;
	p[bcnt].ki=ki;
	p[bcnt].w=w;
	p[bcnt].kp=kp;
	h[u]=bcnt;
}
struct tree{
	int lc,rc;
	long long s;
}tr[20000005];
#define tmid ((lt+rt)>>1)
void add(int &x,int y,int lt,int rt,int p,int t){
	x=++cnt;tr[x]=tr[y];tr[x].s+=t;
	if(lt==rt)return;
	if(p<=tmid)add(tr[x].lc,tr[y].lc,lt,tmid,p,t);
	else add(tr[x].rc,tr[y].rc,tmid+1,rt,p,t);
}
int solve(int x,int y,int r,int lt,int rt,long long p){
	if(lt==rt)return lt;
	long long tx=tr[tr[x].lc].s+tr[tr[y].lc].s-2*tr[tr[r].lc].s;
	if(p<tx)return solve(tr[x].lc,tr[y].lc,tr[r].lc,lt,tmid,p);
	else return solve(tr[x].rc,tr[y].rc,tr[r].rc,tmid+1,rt,p-tx);
}//在权值线段树上二分
#undef tmid
void dfs(int x,int f){
	de[x]=de[f]+1;
	if(x>1)add(rt[x],rt[f],1,1000000000,p[r[x]].ki,p[r[x]].w);
	fa[0][x]=f;
	st[0][x]=p[r[x]].kp;
	for(int i=1;i<17;i++){
		fa[i][x]=fa[i-1][fa[i-1][x]];
		st[i][x]=min(st[i-1][x],st[i-1][fa[i-1][x]]);
	}
	for(int i=h[x];i!=0;i=p[i].prv){
		if(p[i].to==f)continue;
		r[p[i].to]=i;
		dfs(p[i].to,x);
	}
}
pair<int,int> lca(int u,int v){
	int tres=1e9;
	if(de[u]<de[v])swap(u,v);
	if(de[u]>de[v]){
		for(int i=16;i>=0;i--){
			if(de[fa[i][u]]>=de[v]){
				tres=min(tres,st[i][u]);
				u=fa[i][u];
			}
		}
	}
	if(u==v)return {u,tres};
	for(int i=16;i>=0;i--){
		if(fa[i][u]!=fa[i][v]){
			tres=min(tres,st[i][u]);
			tres=min(tres,st[i][v]);
			u=fa[i][u];v=fa[i][v];
		}
	}
	return {fa[0][u],min(tres,min(st[0][u],st[0][v]))};
}
int main(){
	cin>>n;
	for(int i=0;i<17;i++){
		st[i][0]=1e9;
	}
	for(int i=1;i<n;i++){
		cin>>X>>Y>>V>>C>>S;
		addb(X,Y,V,C,S);addb(Y,X,V,C,S);
	}
	dfs(1,0);
	cin>>q;
	for(int i=1;i<=q;i++){
		cin>>X>>Y>>ew;
		tlca=lca(X,Y);	//求出链上s的最小值
		cout<<min(tlca.second,solve(rt[X],rt[Y],rt[tlca.first],1,1000000000,ew))<<'\n';
	}
	return 0;
}
```

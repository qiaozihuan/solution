上午 yyz 讲课，这是一道例题，看着貌似很可做的样子就开写了。然后因为两个 joker 错误调了很久。/ll

注意到我们所选的路径不需要多次经过相同的城市，否则可以等效成前者。

以下 $n$ 为题面中的 $C$，$m$ 为信息条数。

令 $(i,j)$ 表示第 $i$ 列第 $j+1$ 行的点（$1\le i\le n$，$0\le j\le 1$）。设询问 $(x_u,y_u)$ 和 $(x_v,y_v)$ 是否连通，不妨设 $x_u\le x_v$。则我们只需考虑以下四种路径：

1. 自 $(x_u,y_u)$ 向右走蛇形路径至 $(x_v,y_v)$，经过的点满足列数单调不减。
2. 自 $(x_u,y_u)$ 向右走形如 1 的蛇形路径至 $(x_v,1-y_v)$，再向右并掉头向左行至 $(x_v,y_v)$。
3. 自 $(x_u,y_u)$ 向左并掉头向右行至 $(x_u,1-y_u)$，再走形如 1 的蛇形路径至 $(x_v,y_v)$。
4. 自 $(x_u,y_u)$ 向左并掉头向右行至 $(x_u,1-y_u)$，再向右走形如 1 的蛇形路径至 $(x_v,1-y_v)$，最后向右并掉头向左行至 $(x_v,y_v)$。

我们考虑分别维护蛇形路径和掉头。使用线段树较为容易。

对于蛇形路径，我们维护区间左端的两个点和区间右端的两个点（共 $4$ 个点对）的连通关系（仅通过该区间内的边）。显然在仅通过该区间内的边的限制条件下，他们之间的路径一定是蛇形路径。

对于掉头，我们维护区间左端的两个点的连通关系，和区间右端的两个点的连通关系（仅通过该区间内的边）。显然在仅通过该区间内的边的限制条件下，他们之间的路径一定是“向左并掉头向右”或“向右并掉头向左”。

时间复杂度 $\mathcal{O}(n+m\log n)$，空间复杂度 $\mathcal{O}(n)$。

:::info[pushup()]{open}
```cpp
inline node pushup(node u,node v){
	node res;
	res.l=u.l,res.r=v.r;
	res.dp[0]=(u.dp[0]|(valr[v.l][0] & valr[v.l][1] & v.dp[0] & u.val[0][0] & u.val[1][1]));
	res.dp[1]=(v.dp[1]|(valr[v.l][0] & valr[v.l][1] & u.dp[1] & v.val[0][0] & v.val[1][1]));
	res.val[0][0]=((u.val[0][0] & v.val[0][0] & valr[v.l][0])|(u.val[0][1] & v.val[1][0] & valr[v.l][1]));
	res.val[0][1]=((u.val[0][0] & v.val[0][1] & valr[v.l][0])|(u.val[0][1] & v.val[1][1] & valr[v.l][1]));
	res.val[1][0]=((u.val[1][0] & v.val[0][0] & valr[v.l][0])|(u.val[1][1] & v.val[1][0] & valr[v.l][1]));
	res.val[1][1]=((u.val[1][0] & v.val[0][1] & valr[v.l][0])|(u.val[1][1] & v.val[1][1] & valr[v.l][1]));
	return res;
}
```
:::

:::info[路径存在性判断]{open}
```cpp
cin>>uy>>ux>>vy>>vx;
--uy,--vy;
if(ux>vx) swap(ux,vx),swap(uy,vy);
node tmpl=query(1,ux,1),tmp=query(ux,vx,1),tmpr=query(vx,n,1);
if(tmp.val[uy][vy]) cout<<"Y\n";
else if(tmp.val[uy][vy^1] and tmpr.dp[0]) cout<<"Y\n";
else if(tmp.val[uy^1][vy] and tmpl.dp[1]) cout<<"Y\n";
else if(tmp.val[uy^1][vy^1] and tmpl.dp[1] and tmpr.dp[0]) cout<<"Y\n";
else cout<<"N\n";
```
:::

:::success[[SHOI2008] 堵塞的交通 - P4246.cpp]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+10;
int n,valc[maxn],valr[maxn][2];
struct node{
	int l,r,val[2][2],dp[2];
}tree[maxn<<2];
inline node pushup(node u,node v){
	node res;
	res.l=u.l,res.r=v.r;
	res.dp[0]=(u.dp[0]|(valr[v.l][0] & valr[v.l][1] & v.dp[0] & u.val[0][0] & u.val[1][1]));
	res.dp[1]=(v.dp[1]|(valr[v.l][0] & valr[v.l][1] & u.dp[1] & v.val[0][0] & v.val[1][1]));
	res.val[0][0]=((u.val[0][0] & v.val[0][0] & valr[v.l][0])|(u.val[0][1] & v.val[1][0] & valr[v.l][1]));
	res.val[0][1]=((u.val[0][0] & v.val[0][1] & valr[v.l][0])|(u.val[0][1] & v.val[1][1] & valr[v.l][1]));
	res.val[1][0]=((u.val[1][0] & v.val[0][0] & valr[v.l][0])|(u.val[1][1] & v.val[1][0] & valr[v.l][1]));
	res.val[1][1]=((u.val[1][0] & v.val[0][1] & valr[v.l][0])|(u.val[1][1] & v.val[1][1] & valr[v.l][1]));
	return res;
}
void build(int p,int pl,int pr){
	tree[p].l=pl,tree[p].r=pr;
	if(pl==pr){
		tree[p].val[0][0]=tree[p].val[1][1]=1;
		return;
	}
	int mid=(pl+pr)>>1;
	build(p<<1,pl,mid); build(p<<1|1,mid+1,pr);
	tree[p]=pushup(tree[p<<1],tree[p<<1|1]);
}
void update(int pos,int p){
	if(tree[p].l==tree[p].r){
		tree[p].dp[0]=tree[p].dp[1]=tree[p].val[0][1]=tree[p].val[1][0]=valc[tree[p].l];
		return;
	}
	int mid=(tree[p].l+tree[p].r)>>1;
	if(pos<=mid) update(pos,p<<1);
	else update(pos,p<<1|1);
	tree[p]=pushup(tree[p<<1],tree[p<<1|1]);
}
node query(int l,int r,int p){
	if(l<=tree[p].l and tree[p].r<=r) return tree[p];
	int mid=(tree[p].l+tree[p].r)>>1;
	if(r<=mid) return query(l,r,p<<1);
	if(l>mid) return query(l,r,p<<1|1);
	return pushup(query(l,r,p<<1),query(l,r,p<<1|1));
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	char str[10];
	int ux,uy,vx,vy;
	build(1,1,n);
	while(cin>>str){
		if(str[0]=='E') break;
		cin>>uy>>ux>>vy>>vx;
		--uy,--vy;
		if(str[0]=='O'){
			if(ux==vx) valc[ux]=1,update(ux,1);
			else if(ux<vx) valr[vx][vy]=1,update(vx,1);
			else valr[ux][uy]=1,update(ux,1);
		}
		else if(str[0]=='C'){
			if(ux==vx) valc[ux]=0,update(ux,1);
			else if(ux<vx) valr[vx][vy]=0,update(vx,1);
			else valr[ux][uy]=0,update(ux,1);
		}
		else{
			if(ux>vx) swap(ux,vx),swap(uy,vy);
			node tmpl=query(1,ux,1),tmp=query(ux,vx,1),tmpr=query(vx,n,1);
			if(tmp.val[uy][vy]) cout<<"Y\n";
			else if(tmp.val[uy][vy^1] and tmpr.dp[0]) cout<<"Y\n";
			else if(tmp.val[uy^1][vy] and tmpl.dp[1]) cout<<"Y\n";
			else if(tmp.val[uy^1][vy^1] and tmpl.dp[1] and tmpr.dp[0]) cout<<"Y\n";
			else cout<<"N\n";
		}
	}
	return 0;
}
```
:::

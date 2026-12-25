题意简述：给出一棵根为 $1$ 的有根树，支持单点修改；对于子树内所有的数构成的集合，计算所有子集的异或和得到的集合中，查询第 $k$ 小的值。

对于序列上的操作，可以通过线段树合并线性基解决，例[P哥的桶](https://www.luogu.com.cn/problem/P4839)。转移到树上时，由于只有单点修改和子树查询，可以通过 dfs 序来转换成序列操作，原理是一棵树上一个节点的子树内的 dfs 序是连续的，如果是像[幸运数字](https://www.luogu.com.cn/problem/P3292)一样链上查询的话就需要用树链剖分解决。注意本题要求第 $k$ 小的异或和，与另外两题不太一样。

时间复杂度 $O(q\log{n}\log^2{V})$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e4+5,m=21;
int n,q,a[N],w[N],siz[N],tot,id[N];
vector<int>e[N];
void dfs(int x,int fa){
	siz[x]=1;
	id[x]=++tot;//第x个点的dfs序
	a[tot]=w[x];//该dfs序对应的值
	for(int i=0;i<e[x].size();i++){
		int v=e[x][i];
		if(v==fa)continue;
		dfs(v,x);
		siz[x]+=siz[v];
	}
}
//每个线段树上的结点维护一段区间的线性基
struct node{
	int v[m+5];
}tree[N<<2];
//线性基插入
void insert(node &a,int x){
	if(x==0)return;
	for(int i=m;i>=0;i--){
		if(x&(1LL<<i)){
			if(!a.v[i]){
				a.v[i]=x;
				return;
			}
			else x^=a.v[i]; 
		}
	}
}
//重载运算符合并线性基
node operator +(node a,node b){
	node c;
	for(int i=0;i<=m;i++)c.v[i]=a.v[i];
	for(int i=m;i>=0;i--){
		int tmp=b.v[i];
		if(tmp==0)continue;
		insert(c,tmp);
	}
	return c;
}
//清空线性基
void init(node &x){
	for(int i=m;i>=0;i--)x.v[i]=0;
}
#define ls rt<<1
#define rs rt<<1|1
#define mid ((l+r)>>1)

void pushup(int rt){
	tree[rt]=tree[ls]+tree[rs];
}
void build(int l,int r,int rt){
	if(l==r){
		insert(tree[rt],a[l]);//用dfs序对应位置的值建树
		return;
	}
	build(l,mid,ls);
	build(mid+1,r,rs);
	pushup(rt);
}
void update(int l,int r,int rt,int L,int c){
	if(l==r){
    //先清空，再合并
		init(tree[rt]);
		insert(tree[rt],c);
		return;
	}
	if(L<=mid)update(l,mid,ls,L,c);
	else update(mid+1,r,rs,L,c);
	pushup(rt);
}
node query(int l,int r,int rt,int L,int R){
	if(L<=l&&r<=R)return tree[rt];
	node sum;
	if(L<=mid)sum=query(l,mid,ls,L,R);
	if(R>mid){
		if(L<=mid)sum=sum+query(mid+1,r,rs,L,R);
		else sum=query(mid+1,r,rs,L,R);
	}
	return sum;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		e[x].push_back(y);
		e[y].push_back(x); 
	}
	for(int i=1;i<=n;i++)cin>>w[i];
	dfs(1,0);//求dfs序
	build(1,n,1);//建树
	cin>>q;
	while(q--){
		int pos,x,y;
		cin>>pos>>x>>y;
		if(pos==1){
			update(1,n,1,id[x],y);
		}
		else{
			node tmp=query(1,n,1,id[x],id[x]+siz[x]-1);
      //由于子树内的dfs序连续，而x的子树内一共有siz[x]个节点，所有查询的区间就是id[x]～id[x]+siz[x]-1
			node b;
      //用高位消去低位
			for(int i=m;i>=0;i--){
				for(int j=i-1;j>=0;j--){
					if(tmp.v[i]&(1LL<<j))tmp.v[i]^=tmp.v[j];
				}
			}
			int cnt=0;
			for(int i=0;i<=m;i++){
				if(tmp.v[i])b.v[cnt++]=tmp.v[i];
			}
			if(y==1){
				cout<<0<<endl;
				continue;
			}
			y--;//去掉0的情况
			if(y>=(1LL<<cnt)){//非0基有cnt个，一共能组成2^cnt个数，如果y>=2^cnt则无解
				cout<<-1<<endl;
				continue;
			}
			int res=0;
			for(int i=0;i<cnt;i++){
				if(y&(1LL<<i))res^=b.v[i];
			}
			cout<<res<<endl;
		}
	}
	return 0;
} 
```

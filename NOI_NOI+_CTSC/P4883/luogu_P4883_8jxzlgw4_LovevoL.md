## 题目大意

维护一个序列，有区间翻转，区间异或，区间求和几个操作。

## 分析

十分显然的平衡树。

区间翻转和区间求和十分好做，思考如何做区间异或。

观察数据范围：$d < 2^{20}$，即每个数至多有 $20$ 个二进制位，于是可以考虑统计当前节点的子树内每一位 $1$ 的个数 $sumv$，区间异或时 $d$ 时，把 $d$ 为 $1$ 的每一位所对应的 $sumv$ 改为 $siz-sumv$（即原来 $0$ 的个数）即可。

同时注意到 $a\oplus b \oplus c = a \oplus (b \oplus c)$，那么懒标记就像正常的标记维护就行了。

## Code


```cpp
#include<bits/stdc++.h>
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);cout.tie(0);
#define int long long 
#define endl '\n'
using namespace std;
const int maxn=1e5+10;

int n,m,idx,root;

struct node{
	int s[2],fa,siz,add,v,flag,sumv[20];
	void init(int _v,int _fa){
		fa=_fa; v=_v;
		for(int i=0;i<20 && _v;i++){
			if(_v%2)sumv[i]=1;
			_v>>=1;
		} // 按位拆v
	}
}tr[maxn];

void putdown(int u){
	if(tr[u].add){
		int v,_add;
		v=tr[u].s[0]; _add=tr[u].add; tr[v].add^=_add; tr[v].v^=_add;
		for(int i=0;i<20 && _add;i++){
			if(_add%2)tr[v].sumv[i]=tr[v].siz-tr[v].sumv[i];
			_add>>=1;
		}
		v=tr[u].s[1]; _add=tr[u].add; tr[v].add^=_add; tr[v].v^=_add;
		for(int i=0;i<20 && _add;i++){
			if(_add%2)tr[v].sumv[i]=tr[v].siz-tr[v].sumv[i];
			_add>>=1;
		}		
		tr[u].add=0; 
	}
	if(tr[u].flag){
		tr[tr[u].s[0]].flag^=1;
		tr[tr[u].s[1]].flag^=1;
		swap(tr[u].s[0],tr[u].s[1]);
		tr[u].flag=0;
	}
}

void pushup(int u){
	tr[u].siz=tr[tr[u].s[0]].siz+tr[tr[u].s[1]].siz+1;
	int v=tr[u].v;
	for(int i=0;i<20;i++){
		tr[u].sumv[i]=tr[tr[u].s[0]].sumv[i]+tr[tr[u].s[1]].sumv[i];
		if(v%2)tr[u].sumv[i]++;
		v>>=1;
	}
}

//pushup 和 putdown 要计算每一位

void rotate(int x){
	int y=tr[x].fa,z=tr[y].fa;
	int x_y=(x==tr[y].s[1]);
	int y_z=(y==tr[z].s[1]);
	tr[tr[x].s[x_y^1]].fa=y; tr[y].s[x_y]=tr[x].s[x_y^1];
	tr[y].fa=x; tr[x].s[x_y^1]=y;
	tr[z].s[y_z]=x; tr[x].fa=z;
	pushup(y); pushup(x);
}

void splay(int x,int k){
	while(tr[x].fa!=k){
		int y=tr[x].fa,z=tr[y].fa;
		if(z!=k){
			if((x==tr[y].s[0]) ^ (y==tr[z].s[0]))rotate(x);
			else rotate(y);
		}rotate(x);
	}
	if(!k)root=x;
}

int find_k(int k){
	int u=root;
	while(1){
		putdown(u);
		if(tr[tr[u].s[0]].siz>=k)u=tr[u].s[0];
		else if(tr[tr[u].s[0]].siz+1==k)return u;
		else k-=tr[tr[u].s[0]].siz+1,u=tr[u].s[1];
	}
}

/*以上为splay基本操作*/

void insert(int x,int k){//初始插入
	int u=find_k(x),v=find_k(x+1);
	splay(u,0); splay(v,u);
	u=++idx; tr[u].init(k,v);
	tr[v].s[0]=u;
	splay(u,0);
}

void init(){//哨兵
	idx++; tr[idx].init(0,0); tr[idx].s[1]=2;
	idx++; tr[idx].init(0,1); root=1;
} 

void rev(int l,int r){//区间翻转
	int u=find_k(l-1),v=find_k(r+1);
	splay(u,0); splay(v,u);
	tr[tr[v].s[0]].flag^=1;
}

void add_xor(int l,int r,int d){//区间异或
	int u=find_k(l-1),v=find_k(r+1);
	splay(u,0); splay(v,u);
	tr[tr[v].s[0]].add^=d; tr[tr[v].s[0]].v^=d;
	for(int i=0;i<20 && d;i++){
		if(d%2)tr[tr[v].s[0]].sumv[i]=tr[tr[v].s[0]].siz-tr[tr[v].s[0]].sumv[i];
		d>>=1;
	}
}

int query(int l,int r){//区间和
	int u=find_k(l-1),v=find_k(r+1);
	splay(u,0); splay(v,u);
	int ans=0,res=1;
	for(int i=0;i<20;i++){
		ans+=res*tr[tr[v].s[0]].sumv[i];
		res<<=1;
	}
	return ans;
}

signed main(){
	YUANSHEN QIDONG
	init();
	cin>>n>>m;
	for(int i=1;i<=n;i++){int a; cin>>a; insert(i,a);}
	while(m--){
		int op,l,r,d;
		cin>>op>>l>>r;
		if(op==1)rev(l+1,r+1);
		else if(op==2){cin>>d; add_xor(l+1,r+1,d);}
		else cout<<query(l+1,r+1)<<endl;
	}
	return 0;
}

```

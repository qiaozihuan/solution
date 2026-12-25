## 题解：P17396 [ICPC 2018 Shenyang R] The Kouga Ninja Scrolls
### 题目：
[题目传送门](https://www.luogu.com.cn/problem/P17396)
### 思路介绍：
浏览题目后发现是一道神秘数据结构，需要维护序列，支持单点修改，区间查询曼哈顿距离最大的忍者。

一开始我想到用平衡树维护，想了一下需要维护该位置的值，颜色，也就是氏族，还有子树信息，有最大值，次大值，最小值，次小值，仔细想了下有点复杂，因为平衡树按值排序，不能直接维护。

果断舍弃，又发现可以用线段树来维护，先把曼哈顿距离四种表示求出来，转化出四种符号组合的最大值。在线段树上只需要定义这四个值就行，最后答案就是在这四种值中，最大值减最小值的最大值，这里要考虑不同颜色。

此时依据这个构建出线段树，维护一个插入操作和一个合并操作，接下来每次建树和修改时合并即可，剩下就是普通线段树操作。

答案计算的话，如果最大值和最小值颜色不同，那直接计算。如果颜色相同，最大值配不同颜色的次小值，或者不同颜色的次大值配最小值，两者取最大。最后四种符号取最大。
### 时间复杂度：
时间复杂度为 $O((n+m)\log n)$ 轻松通过。恭喜你，直接切蓝。

### 代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls(u) (u<<1)
#define rs(u) (u<<1|1)
const int N=1e5+10;
const int INF=1e18;
int t,n,m,x[N],y[N],col[N];
struct f{
	int mx[4],maxn[4],mn[4],minn[4],cmn[4],cmx[4],cmaxn[4],cminn[4];
}tr[N<<2];
//计算4种符号
inline void get(int id,int v[4]){
	v[0]=x[id]+y[id];
	v[1]=x[id]-y[id];
	v[2]=-x[id]+y[id];
	v[3]=-x[id]-y[id];
}
//插入操作
inline void insert(f &u,int op,int val,int c){
	if(val>u.mx[op]){
		if(c!=u.cmx[op]){
			u.maxn[op]=u.mx[op];
			u.cmaxn[op]=u.cmx[op];
		}
		u.mx[op]=val;
		u.cmx[op]=c;
	}
	else if(val>u.maxn[op]&&c!=u.cmx[op]){
		u.maxn[op]=val;
		u.cmaxn[op]=c;
	}
	if(val<u.mn[op]){
		if(c!=u.cmn[op]){
			u.minn[op]=u.mn[op];
			u.cminn[op]=u.cmn[op];
		}
		u.mn[op]=val;
		u.cmn[op]=c;
	}
	else if(val<u.minn[op]&&c!=u.cmn[op]){
		u.minn[op]=val;
		u.cminn[op]=c;
	}
}
//超长合并
inline f merge(const f &a,const f &b){
	f res;
	for(int i=0;i<4;i++){
		res.mx[i]=res.maxn[i]=-INF;
		res.mn[i]=res.minn[i]=INF;
		res.cmx[i]=res.cmaxn[i]=0;
		res.cmn[i]=res.cminn[i]=0;
	}
	for(int i=0;i<4;i++){
		if(a.cmx[i]){
			insert(res,i,a.mx[i],a.cmx[i]);
		}
		if(a.cmaxn[i]){
			insert(res,i,a.maxn[i],a.cmaxn[i]);
		}
		if(a.cmn[i]){
			insert(res,i,a.mn[i],a.cmn[i]);
		}
		if(a.cminn[i]){
			insert(res,i,a.minn[i],a.cminn[i]);
		}
		if(b.cmx[i]){
			insert(res,i,b.mx[i],b.cmx[i]);
		}
		if(b.cmaxn[i]){
			insert(res,i,b.maxn[i],b.cmaxn[i]);
		}
		if(b.cmn[i]){
			insert(res,i,b.mn[i],b.cmn[i]);
		}
		if(b.cminn[i]){
			insert(res,i,b.minn[i],b.cminn[i]);
		}
	}
	return res;
}
//下面就是普通线段树操作
inline void pushup(int u){
	tr[u]=merge(tr[ls(u)],tr[rs(u)]);
}
inline void build(int u,int l,int r){
	if(l==r){
		for(int i=0;i<4;i++){
			tr[u].mx[i]=tr[u].maxn[i]=-INF;
			tr[u].mn[i]=tr[u].minn[i]=INF;
			tr[u].cmx[i]=tr[u].cmaxn[i]=0;
			tr[u].cmn[i]=tr[u].cminn[i]=0;
		}
		int v[4];
		get(l,v);
		for(int i=0;i<4;i++){
			insert(tr[u],i,v[i],col[l]);
		}
		return;
	}
	int mid=(l+r)>>1;
	build(ls(u),l,mid);
	build(rs(u),mid+1,r);
	pushup(u);
}
inline void update(int u,int l,int r,int val){
	if(l==r){
		for(int i=0;i<4;i++){
			tr[u].mx[i]=tr[u].maxn[i]=-INF;
			tr[u].mn[i]=tr[u].minn[i]=INF;
			tr[u].cmx[i]=tr[u].cmaxn[i]=0;
			tr[u].cmn[i]=tr[u].cminn[i]=0;
		}
		int v[4];
		get(l,v);
		for(int i=0;i<4;i++){
			insert(tr[u],i,v[i],col[l]);
		}
		return;
	}
	int mid=(l+r)>>1;
	if(val<=mid){
		update(ls(u),l,mid,val);
	}
	else{
		update(rs(u),mid+1,r,val);
	}
	pushup(u);
}
inline f query(int u,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr){
		return tr[u];
	}
	int mid=(l+r)>>1;
	f res;
	for(int i=0;i<4;i++){
		res.mx[i]=res.maxn[i]=-INF;
		res.mn[i]=res.minn[i]=INF;
		res.cmx[i]=res.cmaxn[i]=0;
		res.cmn[i]=res.cminn[i]=0;
	}
	if(ql<=mid){
		res=merge(res,query(ls(u),l,mid,ql,qr));
	}
	if(qr>mid){
		res=merge(res,query(rs(u),mid+1,r,ql,qr));
	}
	return res;
}
//计算答案（核心）
inline void solve(int l,int r){
	f res=query(1,1,n,l,r);
	int ans=0;
	for(int i=0;i<4;i++){
		//颜色不同
		if(res.cmx[i]!=res.cmn[i]){
			ans=max(ans,res.mx[i]-res.mn[i]);
		}
		//颜色相同
		else{
			if(res.cmx[i]!=res.cminn[i]&&res.minn[i]!=INF){
				ans=max(ans,res.mx[i]-res.minn[i]);//最大-次小
			}
			if(res.cmaxn[i]!=res.cmn[i]&&res.maxn[i]!=-INF){
				ans=max(ans,res.maxn[i]-res.mn[i]);//次大-最小
			}
		}
	}
	cout<<ans<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	for(int cas=1;cas<=t;cas++){
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			cin>>x[i]>>y[i]>>col[i];
		}
		build(1,1,n);
		cout<<"Case #"<<cas<<":"<<'\n';
		while(m--){
			int op;
			cin>>op;
			if(op==1){
				int k,dx,dy;
				cin>>k>>dx>>dy;
				x[k]+=dx;
				y[k]+=dy;
				update(1,1,n,k);
			}
			else if(op==2){
				int k,c;
				cin>>k>>c;
				col[k]=c;
				update(1,1,n,k);
			}
			else{
				int l,r;
				cin>>l>>r;
				if(l==r){
					cout<<0<<'\n';
					continue;
				}
				solve(l,r);
			}
		}
	}
	return 0;
}
```
主要考验代码能力，思路很好想。

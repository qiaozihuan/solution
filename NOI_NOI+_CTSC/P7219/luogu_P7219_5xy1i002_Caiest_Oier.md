# [P7219](https://www.luogu.com.cn/problem/P7219)     

考虑怎么描述这个不存在星座的限制。我们对 $A_i$ 建出大根笛卡尔树，则发现，不存在星座，等价于每个 $A_i$ 子树内，最多存在一个星星的高度大于 $A_i$。      

到了这一步做法就很明显了，令 $dp_{i,j}$ 表示在 $i$ 子树内，选中的最高星星是 $j$ 的最大价值，合并 dp 相当于将一个 dp 的带限制（不高于 $A_i$）前缀最大值加到另一个 dp 上。于是写一个线段树合并就可以了。最后用总价值减去选中价值的最大值，就是支付代价最小值了。时间复杂度 $O(n\log V)$。     

代码：    

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,A[500003],x[500003],y[500003],c[500003],rtrt,ans;
vector<int>mlst[500003];
int ST[23][500003],lg[500003],fsp[503],fa[500003],lson[500003],rson[500003];
int QueryMin(int l,int r){
	if(A[ST[lg[r-l+1]][l]]<A[ST[lg[r-l+1]][r-fsp[lg[r-l+1]]+1]])return ST[lg[r-l+1]][r-fsp[lg[r-l+1]]+1];
	return ST[lg[r-l+1]][l];
}
void build_cartesian(int l,int r,int p,int mk){
	if(l>r)return;
	int rtwz=QueryMin(l,r);
	if(p==0)rtrt=rtwz;
	else{
		fa[rtwz]=p;
		if(mk==0)lson[p]=rtwz;
		else rson[p]=rtwz;
	}
	build_cartesian(l,rtwz-1,rtwz,0);
	build_cartesian(rtwz+1,r,rtwz,1);
	return;
}
struct SegT{
	int st;
	int ed;
	int num;
	int val;
	int lson;
	int rson;
	int lzmk;
}T[7000003];
int rt[500003],totT;
void pushup(int now){
	T[now].val=max(T[T[now].lson].val,T[T[now].rson].val);
	T[now].num=T[T[now].lson].num+T[T[now].rson].num;
	return;
}
void pushdown(int now){
	if(T[now].lson)T[T[now].lson].lzmk+=T[now].lzmk,T[T[now].lson].val+=T[now].lzmk;
	if(T[now].rson)T[T[now].rson].lzmk+=T[now].lzmk,T[T[now].rson].val+=T[now].lzmk;
	T[now].lzmk=0;
	return;
}
int build(int l,int r){
	T[++totT].st=l;
	T[totT].ed=r;
	T[totT].num=T[totT].val=T[totT].lson=T[totT].rson=T[totT].lzmk=0;
	return totT;
}
void modify(int now,int wz,int val){
	if(T[now].st==T[now].ed){
		T[now].val=max(T[now].val,val);
		T[now].num++;
		return;
	}
	pushdown(now);
	if(wz<=((T[now].st+T[now].ed)>>1)){
		if(!T[now].lson)T[now].lson=build(T[now].st,((T[now].st+T[now].ed)>>1));
		modify(T[now].lson,wz,val);
	}
	else{
		if(!T[now].rson)T[now].rson=build(((T[now].st+T[now].ed)>>1)+1,T[now].ed);
		modify(T[now].rson,wz,val);
	}
	pushup(now);
	return;
}
int Query(int now,int rgt){
	if(!now)return 0;
	if(T[now].ed<=rgt)return T[now].val;
	if(T[now].st>rgt)return 0;
	pushdown(now);
	return max(Query(T[now].lson,rgt),Query(T[now].rson,rgt));
}
int mxv1,mxv2,lmt;
int merge(int X,int Y){
	if((!X)&&(!Y))return 0;
	if((!X)){
		mxv2=max(mxv2,Query(Y,lmt));
		T[Y].lzmk+=mxv1;
		T[Y].val+=mxv1;
		return Y;
	}
	if((!Y)){
		mxv1=max(mxv1,Query(X,lmt));
		T[X].lzmk+=mxv2;
		T[X].val+=mxv2;
		return X;
	}
	if(T[X].st==T[X].ed){
		if(T[X].st<=lmt)mxv1=max(mxv1,T[X].val),mxv2=max(mxv2,T[Y].val);
		T[X].val=max(T[X].val+mxv2,T[Y].val+mxv1);
		return X;
	}
	pushdown(X);
	pushdown(Y);
	T[X].lson=merge(T[X].lson,T[Y].lson);
	T[X].rson=merge(T[X].rson,T[Y].rson);
	pushup(X);
	return X;
}
void dfs(int now){
	rt[now]=build(1,1000000000);
	for(auto i:mlst[now])modify(rt[now],y[i],c[i]);
	if(lson[now]){
		dfs(lson[now]);
		mxv1=mxv2=0;
		lmt=A[now];
		rt[now]=merge(rt[now],rt[lson[now]]);
	}
	if(rson[now]){
		dfs(rson[now]);
		mxv1=mxv2=0;
		lmt=A[now];
		rt[now]=merge(rt[now],rt[rson[now]]);
	}
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	for(int i=0;i<=30;i++)fsp[i]=(1<<i);
	for(int i=2;i<=500000;i++)lg[i]=lg[i>>1]+1;
	cin>>n;
	for(int i=1;i<=n;i++)cin>>A[i];
	for(int i=1;i<=n;i++)ST[0][i]=i;
	for(int i=1;fsp[i]<=n;i++){
		for(int j=1;j+fsp[i]-1<=n;j++)if(A[ST[i-1][j]]<A[ST[i-1][j+fsp[i-1]]])ST[i][j]=ST[i-1][j+fsp[i-1]];else ST[i][j]=ST[i-1][j];
	}
	cin>>m;
	for(int i=1;i<=m;i++)cin>>x[i]>>y[i]>>c[i];
	for(int i=1;i<=m;i++)mlst[x[i]].emplace_back(i);
	build_cartesian(1,n,0,0);
	dfs(rtrt);
	for(int i=1;i<=m;i++)ans+=c[i];
	ans-=T[rt[rtrt]].val;
	cout<<ans;
	return 0;
}
```

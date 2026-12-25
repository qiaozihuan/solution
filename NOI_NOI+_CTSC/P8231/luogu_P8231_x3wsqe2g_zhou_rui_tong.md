第一道自己思考出的没降蓝的紫题。

## 题目大意
一个 $n \times m$ 的网格，每个格有权值，有 $T$ 组修改，每组修改会减少多个格子的权值。

问每个矩形最后一次总和大于给定值是第几组修改。注意 $0$ 和 $-1$。

## 分析
先将询问转化，将矩形的需求量改为原矩形总和减需求量。可以用二位前缀和处理。

得到一个值 $v$，意为矩形内减少的数量不可超过 $v$。

于是 `check` 只需用二维树状数组检查一下矩形内修改总和。

一个个二分肯定不行，考虑整体二分。

二分答案一个矩形最后一次合法天数，首先将天数小于等于 $mid$ 的修改加入二维树状数组。

对每一个询问看一下矩形和决定去左边还是右边。

注意，如果前 $mid$ 天的总和不超过 $v$，但是前 $mid+1$ 天的总和超过 $v$，那么答案还是再左边，于是再开一个二维树状数组，记录天数为 $mid+1$ 的修改。查询时将两个树状数组相加，如果是去右边则将 $v$ 减去第一颗树状数组的总和。

似乎可以二分不合法的第一天，最后再减一，这样就只用一颗树。~~看题解这么写。~~

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,m,g,T,P,N,S[50005],M;
ll f[505][505],h[505][505],v;
struct clr{
	bool p;
	int x,y;
}C[250005];
struct qur{
	int lx,ly,rx,ry,i;
	ll v;
}a[50005],c[50005];
struct ops{
	int x,y,t;
	ll v;
}u[100005];
void add(bool p,int x,int y,ll v){
	for(int i=x;i<=n;i=i+(i&-i)){
		for(int j=y;j<=m;j=j+(j&-j)){
			if(!p){
				if(f[i][j]==0){
					M++;
					C[M]={0,i,j};
				}
				f[i][j]+=v;
			}
			else{
				if(h[i][j]==0){
					M++;
					C[M]={1,i,j};
				}
				h[i][j]+=v;
			}
		}
	}
	return ;
}
ll sum(bool p,int x,int y){
	ll s=0;
	for(int i=x;i>=1;i=i-(i&-i)){
		for(int j=y;j>=1;j=j-(j&-j)){
			if(!p)s=s+f[i][j];
			else s=s+h[i][j];
		}
	}
	return s;
}
void sol(int L,int R,int l,int r,int st){
	if(l>r)return ;
	if(L==R){
		for(int i=l;i<=r;i++){
			S[a[i].i]=L;
		}
		return ;
	}
	int mid=(L+R)>>1,sr=st,k=l,m=r;
	for(int i=st;i<=N;i++){
		if(u[i].t>mid+1)break;
		if(u[i].t==mid+1)add(1,u[i].x,u[i].y,u[i].v);
		if(u[i].t<=mid){
			add(0,u[i].x,u[i].y,u[i].v);
			sr=i+1;
		}
	}
	for(int i=l;i<=r;i++){
		v=sum(0,a[i].rx,a[i].ry)-sum(0,a[i].lx-1,a[i].ry)-sum(0,a[i].rx,a[i].ly-1)+sum(0,a[i].lx-1,a[i].ly-1);		
		if(v+sum(1,a[i].rx,a[i].ry)-sum(1,a[i].lx-1,a[i].ry)-sum(1,a[i].rx,a[i].ly-1)+sum(1,a[i].lx-1,a[i].ly-1)<=a[i].v){
			a[i].v-=v;
			c[m]=a[i];
			m--;
		}
		else{
			c[k]=a[i];
			k++;
		}
	}
	for(int i=l;i<=r;i++)a[i]=c[i];
	for(int i=1;i<=M;i++){
		if(!C[i].p)f[C[i].x][C[i].y]=0;
		else h[C[i].x][C[i].y]=0;
	}
	M=0;
	sol(L,mid,l,m,st);
	sol(mid+1,R,m+1,r,sr);
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>f[i][j];
			f[i][j]=f[i-1][j]+f[i][j-1]-f[i-1][j-1]+f[i][j];
		}
	}
	cin>>g;
	for(int i=1;i<=g;i++){
		cin>>a[i].lx>>a[i].ly>>a[i].rx>>a[i].ry>>a[i].v;
		a[i].i=i;
		a[i].v=f[a[i].rx][a[i].ry]-f[a[i].lx-1][a[i].ry]-f[a[i].rx][a[i].ly-1]+f[a[i].lx-1][a[i].ly-1]-a[i].v;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			f[i][j]=0;
		}
	}
	cin>>T;
	for(int i=1;i<=T;i++){
		cin>>P;
		while(P--){
			N++;
			cin>>u[N].x>>u[N].y>>u[N].v;
			u[N].t=i;
		}
	}
	sol(0,T+1,1,g,1);
	for(int i=1;i<=g;i++){
		if(S[i]<=T)cout<<S[i]<<" ";
		else cout<<"-1 ";
	}
    return 0;
}
```

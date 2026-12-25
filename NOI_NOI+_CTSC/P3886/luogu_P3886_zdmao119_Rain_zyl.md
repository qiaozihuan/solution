## 题目大意

给你一个 $n\times n$ 的带权矩阵，求单个四连通块的最大权值和。

## 题目分析

这道题需要维护连通性，考虑使用轮廓线 dp。

我们记录轮廓线上 $n$ 个点的连通性，只需要用一个能够去重的表达方式即可。我用的方法是直接从左到右分配连通块的编号。

然后分类讨论左边和上面的点：

- 当前点不选

则只需上面的点所在的连通块不仅只有他一个点还在轮廓线上即可，否则那个连通块无法在之后与其他连通块合并。

- 选择当前点

如果左边和上面都存在被选的点，则直接合并对应连通块。

只存在一个则继承连通块。

否则新建连通块即可。

简单转移就可以了，记得用 map 存状态。


```cpp
#include<bits/stdc++.h>
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define repn(x) rep(x,1,n)
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
using namespace std;
const int N=15,inf=(1LL<<31)-1;
int n,a[N][N],w[N],id[N],m,c[N],ans=-inf;
map<int,int>P[2]; 
int val(int p,int k){return w[p-1]*k;}
int get(int s,int p){return s/w[p-1]%6;}
int trans(int s){
	rep(i,1,6)id[i]=0;m=0;
	repn(i){
		int w=get(s,i);
		if(!w)continue;
		if(!id[w])id[w]=++m;
		s+=val(i,id[w]-w);
	}
	return s;
}
int merge(int s,int x,int y){
	repn(i)if(get(s,i)==y)s+=val(i,x-y);
	return trans(s); 
}
void sol(bool nw,int s,int w){
	s=trans(s);
	if(!P[nw].count(s))P[nw][s]=w;
	else P[nw][s]=max(P[nw][s],w);
}
int main(){
	n=read(),w[0]=1,P[0][0]=0;
	repn(i)repn(j)a[i][j]=read(),ans=max(ans,a[i][j]);
	bool now=0;
	repn(i)w[i]=w[i-1]*6;
	repn(i)repn(j){
		now^=1;
		for(auto nw:P[now^1]){
			int s=nw.first,w=nw.second,tot=0,lk=j==1?0:get(s,j-1),uk=get(s,j),Wl=lk>0,Wu=uk>0,W=Wl+Wu;
			rep(k,0,5)c[k]=0;
			repn(k)tot=max(tot,get(s,k)),c[get(s,k)]++;
			if(tot==1)ans=max(ans,w);
			if(!(Wu&&c[uk]==1))sol(now,s-val(j,uk),w);
			w+=a[i][j];
			if(!W)sol(now,trans(s+val(j,tot+1)),w); 
			else if(W==2)sol(now,merge(s,lk,uk),w);
			else if(Wl)sol(now,s+val(j,lk),w);
			else sol(now,s,w);
		}
		P[now^1].clear();
	}
	for(auto nw:P[now]){
		int s=nw.first,w=nw.second,tot=0;
		repn(k)tot=max(tot,get(s,k));
		if(tot==1)ans=max(ans,w);
	}
	cout <<ans;
	return 0;
}

```

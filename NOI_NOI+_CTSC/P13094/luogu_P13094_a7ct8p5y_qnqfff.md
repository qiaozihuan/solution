### 思路

考虑每个点能贡献到的区间。

设 $L_i$ 表示 $i$ 往左第一个 $j$ 满足 $x_i\le x_j$ 且 $y_i\le y_j$，$R_i$ 表示 $i$ 往右第一个符合条件的 $j$，求出 $L_i$ 和 $R_i$ 是简单的，因为这是个三维偏序，$\operatorname{cdq}$ 分治即可。

现在对于一个区间 $[l,r]$，只要求出有多少个 $i$ 满足 $L_i<l\le i\le r<R_i$ 即可。

考虑扫描线，对于一个点 $i$，我们在 $i$ 时加入，$R_i$ 时删除，查询用 $L_i<l$ 的数量减去 $i<l$ 的数量即可，树状数组维护。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,L[1000010],R[1000010],ans[1000010];struct Info{int x,y,id;}a[1000010];vector<int>M[1000010];vector<array<int,2>>Q[1000010];
struct Bit1{
	int c[1000010];
	void add(int x,int y){for(;x;x-=x&-x) c[x]=max(c[x],y);}
	int ask(int x){int ans=0;for(;x<=1e6+1;x+=x&-x) ans=max(ans,c[x]);return ans;}
	void clr(int x){for(;x;x-=x&-x) c[x]=0;}
}T;
struct Bit2{
	int c[1000010];
	void add(int x,int y){for(;x<=n+1;x+=x&-x) c[x]+=y;}
	int ask(int x){int ans=0;for(;x;x-=x&-x) ans+=c[x];return ans;}
}A,B;
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i].x=read()+1,a[i].id=i;for(int i=1;i<=n;i++) a[i].y=read()+1;
	function<void(int,int,int)>cdq=[&](int l,int r,int op){
		if(l==r) return ;int mid=(l+r)>>1;cdq(l,mid,op);cdq(mid+1,r,op);
		for(int j=mid+1,i=l;j<=r;j++){
			for(;i<=mid&&a[i].x>=a[j].x;i++) T.add(a[i].y,!op?a[i].id:n-a[i].id+1);
			if(!op) L[a[j].id]=max(L[a[j].id],T.ask(a[j].y));else R[a[j].id]=max(R[a[j].id],T.ask(a[j].y));
		}for(int k=l;k<=mid;k++) T.clr(a[k].y);
		inplace_merge(a+l,a+mid+1,a+r+1,[&](Info x,Info y){return x.x>y.x;});
	};cdq(1,n,0);sort(a+1,a+1+n,[&](Info x,Info y){return x.id>y.id;});cdq(1,n,1);for(int i=1;i<=n;i++) R[i]=n-R[i]+1;
	for(int i=1;i<=n;i++) M[i].push_back(i),M[R[i]].push_back(-i);
	for(int i=1;i<=m;i++){int l=read(),r=read();Q[r].push_back({l,i});}
	for(int i=1;i<=n;i++){
		for(auto j:M[i]) A.add(L[abs(j)]+1,(j<0?-1:1)),B.add(abs(j),(j<0?-1:1));
		for(auto j:Q[i]) ans[j[1]]=A.ask(j[0])-B.ask(j[0]-1);
	}for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
